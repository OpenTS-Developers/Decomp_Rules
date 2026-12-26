# VC5 residual toolkit: IDs, numbering, scheduling and frames

Seen on: VC5 (Dune 2000): pinned C2 SHA-256 `6d1406af…`, read statically in IDA and checked by controlled replays of captured IL.
Mechanism details, addresses and per-function measurements: [VC5 internals research](research/internals.md).
Tools: [vc5il](https://github.com/OpenTS-Developers/Decomp_Toolkit/blob/main/vc5il/README.md) in the toolkit.

## Mechanisms

1. C1XX assigns front-end IDs from one TU-wide counter to declarations, parameters, locals, block scopes and string literals.
   Earlier includes, declarations and bodies affect later IDs. A literal costs one ID at first use, each distinct include costs one even if empty,
   and an explicit cast costs one even without a code change. Repeating an identical prototype cost zero IDs. A subsequent definition
   added one ID per parameter. **Lead:** repeating a prototype with named parameters may cost one ID per name.
2. C2 sorts the operands of commutative/associative nodes by a key whose low 16 bits are an XOR hash of the leaves' front-end IDs. One bit of one
   symbol's ID can decide operand and evaluation order. Source operand swaps cannot change this order; only the keys can.
   For plain variables in a sum the order of their declarations can decide, so the order of `extern`s and of whole headers matters beside the count.
3. Address constants (`&global`, literals) are commoned in 64 buckets keyed by `ID & 0x3F`; `ID mod 64` can change register-allocation ties.
4. Inside a function, C2 numbers and the EAX→ECX→EDX register rotation reset per function. They depend on the function's own code, not the TU.
5. Global allocation orders live ranges by priority, then a definition-order key (the last eligible definition met in a backward walk per block).
6. Frame slots: candidates sorted by size, then by accumulated reference weight (one per optimized operand reference; loop depth does not count).
   Equal weights keep incremental history. Above 0x80 raw bytes a density sort (`1000 * weight / size`) reorders slots. There is no direct
   declaration-order key.
7. The scheduler orders a block's ready list by DAG priority (height, successor count, flags), then by IL position. Ties follow statement order;
   the scheduler has no direct front-end-ID key.
8. Dead-definition pruning runs before allocation. Late allocator or frame tuning cannot restore a definition that was already deleted.

Matching consequence: an operand-order or register residual that resists every local rewrite, and flips when unrelated declarations are added or
removed, usually needs the original ID landscape (headers, include order, discarded bodies, member declarations, literal first-use order), not a
different expression spelling.

## Symptom → lever

| Symptom | Mechanism | Check with | Lever |
| --- | --- | --- | --- |
| Operands of `+ * & \| ^ ==` or two call trees in the other order; source swaps have no effect | 2 | `landscape.py`, `idsens.py`, `slotsearch.py` | include order (`includeclimb.py`), evidenced declarations |
| A residual flips when unrelated declarations or earlier functions change | 2, 3 | `landscape.py` | same |
| `mov reg, imm` versus a constant register, or `push offset literal` order | 3, 5 | `idsens.py` on the literal/global | include order, literal first-use order (`litorder.py`) |
| EAX/ECX/EDX swapped in a short sequence, same instructions | 4 after an evaluation-order change | `fdis.py`, then mechanism 2 checks | fix the order, not the registers |
| ESI/EDI/EBX/EBP swapped between long-lived variables | 5 | `landscape.py` if ID-driven, else use counts | reference counts, lifetimes, evidenced reuse of a variable |
| Same instructions in another order inside a block | 7 | `firstdiv.py` (kind `schedule`), `initperm.py` | dependence shape; statement order on ties |
| Stack slots permuted, same frame size | 6 | `ws slots`, `frameslots.py`, `traceweights.py`, Crimson frame replay | reference counts and lifetimes |
| Value reloaded from its home in the original, kept in a register in ours | 5, demotion, earlier copy propagation | `tracealloc.py`, `volsens.py` | evidenced reuse, lifetimes, access-specific preservation |
| Original dead definition absent in ours | 8 | `traceir.py` early/effects/unlink | locate the deletion before tuning allocation |

## Procedure

1. Run `census.py --modules MODULE`. Check for fresh `out.obj.census.json` before `firstdiv.py --module MODULE`.
   Measure candidates with `variant.py` or `multiflag.py`.
2. For an ID-sensitive residual, capture the module's IL (base, and a copy shifted by a known number of typedefs). Run a landscape of top-of-TU and
   function-boundary insertions. An improving shift means the residual is an ID effect.
3. Find the deciding symbols with single-ID shifts or bit flips (`idsens`, `volsens`) and the insertion points (`slotsearch`).
4. Translate the required shift into an evidence-supported source hypothesis: include order, a missing system or project header, a discarded body
   (for example PSX-evidenced names and strings), class member declarations, literal first-use order, or locals and block scopes in an earlier
   function. Compile the actual source change and measure the TU net, including other TUs if a header changed.
5. Moving a real declaration to where only its user needs it (a header prototype used by one `.cpp`, moved after that file's includes) is a
   legitimate lever; measure it across all TUs.
6. Remove redundant casts before anything else: decompiled source has many that the original did not, and each one shifts every later ID. An
   unused include shifts a function's local IDs against its header symbols' IDs, which casts cannot do, so test unused includes too.
7. Remapped or patched IL is a diagnostic. It never replaces compiling the source, it is not evidence of an original identifier, and a diagnostic IL
   object is never selected as a build output.

## ID donor rewrites

Seen on: VC5 (Dune 2000) (CanPlace, RefreshINetChannelListBox, CInterface constructor)

A behavior-identical rewrite that compiles its own function to identical code can add or remove front-end IDs and flip a later ID-sensitive
function to exact. Measured costs: `if (a && b)` 3, nested ifs 4, `if (a || b)` 4; if/else assignment 5 versus ternary 3; a named temporary or
block local +1; `!a` with swapped branches, and early return versus nesting, 0.

Some functions depend only on the TU's total ID count (a 32-ID band of the next-free ID); shifting IDs above the last function detects this.

An ID offset after the includes can make every function in a TU exact. Most effects repeat every 512 IDs, some every 1024 or 4096.
Sweep 0 to 511. For the best offset `k`, test `k + 512`, `k + 1024` and so on through the relevant period.
Two offsets at different points suggest a wrong form between them. Unused statics and fully expanded inlines still consume IDs.

To use a donor: find the needed delta and window with `slotsearch`/`idsens`, pick a natural donor form in the same `.cpp` before the target, confirm
that the donor's own code is identical, and confirm that no exact function is lost TU-wide. Reject awkward forms. A donor is genuine code only
while it reads naturally.

## Limits

- Do not add padding declarations, dummy locals, unevidenced headers or invented callees to reach an ID residue. An ID shift measures what the
  original TU contained; it does not license fabricating its contents.
- Reconstruction aids must cost no IDs in matching builds. Guard static layout checks so they expand to nothing in matching builds and are
  verified in a separate pass (for example a `LAYOUT_CHECK` macro enabled only by a `/Zs` syntax-check build; the game profile names its own).
  Bare typedef checks cost IDs: before the guard, 436 unguarded checks moved every TU, and one header's checks swung the all-module total by
  −1233 B to +629 B.
- Do not use a fixed function ID as a proxy for stable local numbering, and do not transplant a global-ID bit rule to a local-ID context.
- Check generated-number sensitivity on the target, separately from the TU. Never keep a generated seed that overlaps shifted source IDs.
- Explicit casts leave a trace in the numbering even when they change no instruction. Before dropping a "needless" cast, check that the whole file
  still closes with the same single amount. When it stops closing, undo each change alone: the one that restores it was in the original
  (Dune's `ModelAddUnit` keeps six `(u1)` casts for this reason). A second build of the same source, such as Dune's PlayStation program,
  settles which of two shapes with equal code is original.
- A matching result does not by itself establish an original declaration: not an array, a wider or narrower type, a `volatile` qualifier, or a
  flags declaration inferred from one instruction (such as `AND AL`). A machine DWORD reload does not prove a wider source declaration.
- Preserve exacts by raw bytes and canonical relocation targets/addends, not by the displayed score. Removing a local can keep every byte of one
  function and change a later function's global operands; a score that compares relocations by target data (diffzilla's `data-value`
  criterion) does not detect that, so check `reloc-diff` rows and the raw relocation targets.
- Reject a whole-TU trade that improves one function while regressing the target or another exact.
- Preserve raw storage classes and resolver evidence for link aliases; do not fake a typed fold, copy a donor's invented callee aliases, or add
  symbol mappings to hide the difference.

## Working with the tools

- Write files that contain backslashes with an editor tool, not shell heredocs, which mangle `\b` and `\n`.
- An environment variable (named in the vc5il README) points the tools at another source checkout.
  Do not edit a tool or source file while a background search reads it.
