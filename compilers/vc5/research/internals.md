# VC5 internals: front-end IDs, C2 numbering and the choices they steer

Seen on: VC5 (Dune 2000) unless a section says otherwise.
The normative summary is [the VC5 residual toolkit](../id-numbering.md); the pack index is [rules.md](../rules.md).

Local research used the pinned VC5 toolchain (CL 11.00.7022, `C1XX.DLL` 11.00, `C2.EXE` 11.00, SHA-256 `6d1406af…`).
Unlike the [Crimson C2 supplement](crimson-c2/README.md), every mechanism here was read in this compiler and checked by experiment:
static reading in IDA, then controlled replays of captured intermediate language (IL) through the real `C2.EXE`.
Addresses refer to `C2.EXE` (image base 0x400000); the IDB carries the names used below (prefix `c2_`).
The tools are in [vc5il](https://github.com/OpenTS-Developers/Decomp_Toolkit/blob/main/vc5il/README.md) in the toolkit.

## Summary

1. C1XX gives every declaration, parameter, local, block scope and string literal a **front-end ID** from one TU-wide counter.
   IDs depend on everything parsed earlier: includes, include order, header contents, earlier functions and their locals.
2. C2 uses those IDs as **tie-breakers** in several places. The most important is the commutative-operand sort key, whose lowest
   16 bits are an XOR hash of the leaves' IDs. One bit of one symbol's ID can therefore decide operand and evaluation order.
3. Inside a function C2 also has its own **C2 numbers** (pool records, reset per function) and a **register rotation**
   (EAX→ECX→EDX, reset per function). These depend on the function's own code, not on the rest of the TU.
4. The "numbering residuals" seen in Dune are mostly mechanism 2: our TUs give some symbols different IDs from the original TU.
   Mechanism 3 explains register swaps that no ID change can fix.

Matching consequence: an operand-order or register residual that resists every local rewrite, and flips when unrelated declarations
are added or removed, usually needs the original **ID landscape** (headers, include order, discarded bodies, member declarations,
literal first-use order) rather than a different expression spelling.

## 1. Pipeline and IL capture

`CL` runs `C1XX.DLL` in-process, writes IL files to `%TEMP%`, then runs `C2.EXE`. C2 receives its command line in the
environment variable `MSC_CMD_FLAGS`; `-il <prefix>` names the IL files. `CL /B2<exe>` substitutes the back end, so a small
wrapper can copy the IL and then start the real C2. Replaying a saved IL with the same `MSC_CMD_FLAGS` reproduces the object exactly.

IL streams (suffix after the prefix): `ex` (function bodies), `gl` (globals, function records), `sy` (per-function local symbols),
`in` (inline/initializer list), `db` (PDB path and timestamp). Facts needed to edit them:

| Item | Encoding |
| --- | --- |
| Symbol ID in `ex`/`sy`/`gl`/`in` | 15-bit varint: `v < 0x8000` → one LE word; else word `0x8000 | v & 0x7FFF`, then word `v >> 15` |
| `gl` bytes 7..10 | raw 32-bit next-free ID (total IDs in the TU) |
| `gl` function records | 0x80-tagged 32-bit offsets of the body in `ex` and of its local block in `sy` |
| `ex` records `4f 16 LL LL …` | two copies of a record length; grows when an ID inside needs four bytes |
| function body start in `ex` | `4f 1f 80 00 08 a0 00 4f 20 08`, then `… 53 53 26 <function id>` |
| line / file markers in `ex` | `4f 01 <line>`, `4f 02 <file id>` |
| `sy` local record | `01 <scope> <id> 00 <name>\0 <2> <2> <size word> <flags> 00`; flags bit 0x20 = address taken. C2 codegen ignores this bit: address-taken behaviour comes from the address operations in `ex` |

Two captures that differ only by N leading `typedef int x;` lines differ only in ID fields (+N), line markers and the listed offsets.
The tools use this to locate every ID field, then rewrite IDs and re-encode offsets/lengths. Remapped IL replayed through C2 is
the exact experiment "same source, different IDs".

## 2. Front-end ID costs (C1XX)

Measured as the change in `gl`'s next-free ID; one TU, `/O2 /GX`. IDs are assigned when the construct is parsed.

| Construct | IDs |
| --- | ---: |
| `typedef`, `extern int g;`, global definition, `static int`, `const int K = 5;` | 1 each |
| prototype `void f();` | 1 |
| prototype `void f(void);` | 2 |
| prototype with n named or unnamed parameters | 1 + n |
| identical redeclaration of an existing prototype | 0 |
| definition of a variable already declared `extern` | 0 (the `extern` paid 1) |
| prototype followed by the definition | prototype 1 + n, definition adds its own n parameters again (prototype parameters are separate symbols) |
| `enum` | 1 + one per enumerator |
| `struct`/`class` definition (any number of data members) | 7 |
| … each member-function declaration | +1 |
| … inline member-function body | +3 (function, `this`, body) |
| … virtual function | +2 |
| function definition `void f() {}` | 2, + 1 per parameter, + 1 per local, + 1 per block scope that declares locals |
| string literal | 1, **at its first use in the TU**; later uses of the same literal reuse it |
| C `goto` label (with its use) | 2 |
| inline-asm label | 1 (asm instructions themselves cost nothing) |
| `sizeof`/`offsetof` in a constant expression (array bound, enumerator, static assert) | +1 each, even when repeated |
| static assert `typedef char X[(c) ? 1 : -1];` | 1 + one per `sizeof`/`offsetof` in `c`; repeating the same typedef name still pays the `sizeof`s |
| `#define`, unused macro | 0 (only expanded declarations count) |
| template declaration (unused) | 1 |
| `#include <windows.h>` (full) | 28,795 |
| CRT headers after `windows.h` | `stdio` 295, `math` 336, `time` 65, `malloc` 41, `memory` 27, `process` 211, `io` 222, `direct` 52, `conio` 62, `float` 35, `dos` 15, `new` 18 |

Within a function, parameters are numbered before locals, and locals in declaration order, with literals and block scopes
interleaved where they are parsed. The `sy` stream lists parameters in reverse, then each scope's locals.

The cost of removing a volatile workaround must separate its qualifier from its address/cast syntax.
Header-free `/O2 /GX` controls give the same ID count for ordinary and directly volatile scalar declarations.
An ordinary or volatile pointer-cast access through `&local` costs one extra ID per occurrence in those controls.
The exact C1XX internal construct consuming that ID is unresolved; this is not a universal rule for all cv-qualified types.

## 3. C2 per-function numbering

| Mechanism | Address | Behaviour |
| --- | --- | --- |
| reset | `c2_func_symbol_pools_reset` 0x440180 | per function: counter = 0; pre-creates four 32-record chunks: kinds 4/5 → 0–31, 7/8 → 32–63, 3/6 → 64–95, other → 96–127 |
| chunk | `c2_sym_pool_new_chunk` 0x40425D | 32 records, numbered consecutively from the shared counter; later chunks continue the count |
| record | `c2_sym_alloc_from_pool` 0x401968 | a record keeps its pre-assigned number (+0x1C) when recycled |
| lazy creation | `sub_4128E2` | a source symbol gets its C2 record the first time it is needed (kind from storage class/type) |
| sparse bitsets | `c2_sparse_bitset_set` 0x401116 | keyed by C2 number: word `n & ~31`, bit `n & 31`; iteration is ascending C2 number |

So a local's C2 number follows first use within its pool, not declaration order. Reordering `sy` records alone had no effect in a
controlled test; declaration order matters only through the front-end IDs it assigns.

## 4. Where IDs and numbers steer code

### 4.1 Commutative operand order (the main "numbering" mechanism)

`c2_tree_canonicalize` 0x407DBB walks expression trees. For every node it stores a key at +0x0C (`c2_tree_sort_key` 0x407F5C):

```
key = [Ershov number : 8][non-constant leaf count : 8][tree_hash16 : 16]
```

Operand lists of commutative/associative nodes are merge-sorted (stable, `c2_list_merge_sort` 0x40AD4B) by key, **descending**
(`c2_key_cmp_desc` 0x4046CC). `c2_tree_hash16` 0x40801A:

| Node | Hash (16 bits) |
| --- | --- |
| user symbol (local, parameter, global, literal) | `ID_hi16 ^ ID_lo16`, i.e. the front-end ID for IDs < 65,536 |
| C2 temporary (record kind 3) | its C2 number |
| address of a symbol | front-end ID |
| memory operand (kinds 5/6) | `fold16(offset) ^ node_opcode_word_at_4 ^ hash(base)` |
| integer constant | `fold16(value ^ f(type))` |
| operator (kinds 11–20) | `opcode_word ^` XOR of the children's hashes |

Ershov byte: leaves 0. For an operator, start from the first child's value; each later child with a higher value sets it to that
value + 1, and a child with an equal value adds 1 (so it depends on the current operand order). Kind 13 then adds 7, kind 17 adds 5.
The leaf-count byte sums the children's counts; constants (kinds 7/8) count 0, so they sort after non-constant leaves.

Consequences, all confirmed by replay:

- Swapping operands in source cannot change the order; only the keys can.
- When the Ershov numbers and leaf counts tie, the operand with the larger XOR hash is evaluated first.
- A symbol that appears in both operands cancels out of their difference. The order is then decided by **one bit of that symbol's
  ID**: the highest set bit of the XOR of everything else. Examples: `gAttr` bit 6 in a lab case (period 128); Dune
  `gUnitTemplateAttributes` bit 8 in `CEnemyAI::GetUnitStrength` (period 512, exactly half the IDs flip it).
- When type words differ (e.g. a byte load versus a parameter), the deciding bit can be high, such as bit 10. Then only large ID
  changes, such as crossing a multiple of 0x400, flip the order. Dune `GetEnemyBaseWaypoint` needs ≥ ~106 more IDs before its
  parameters, which the PSX-evidenced discarded bodies supply.
- Evaluation order then changes register picks through the rotation (4.5) and scheduling, so the visible residual is usually a
  register or instruction-order swap, not an operand swap.

Memory-field correction: the WORD at node +4 is the node opcode, not its datatype at +0Ah.
A checked opcode-290 memory leaf flips order against a scalar when their frontend IDs change, exactly as the XOR key predicts.
An unused in-class inline costs four frontend IDs in that control; this is not a universal cost for arbitrary helpers.

### 4.2 Address-constant commoning (period 64)

`c2_addrconst_pass` 0x41FD63 hashes address constants (`&global`, string literals) and constants into 64 buckets keyed by
`front-end ID & 0x3F` (or `value & 0x3F`): `c2_addrconst_common` 0x4259EE inserts at the bucket head and numbers entries in
encounter order. `c2_addrconst_release` 0x42A59F later walks buckets 0..63 and frees unused live ranges onto the free list. Later
live ranges reuse those records **with their numbers**, so `ID mod 64` of a literal or global address changes register-allocation
ties. Dune example: the literal `"Invalid array index"` in `HandleGameLoopEvents` (gain for +2, +3, +7, +12 mod 64).

For eligible kind-7 immediates, `c2_addrconst_common` 0x4259EE compares only the DWORD value at operand +18h,
not the incoming operand type. A new common symbol uses internal type 1004h and size 4.
Caller eligibility is separate; this is not a universal rule for every source literal type.
LoadMission already has commoned zero/one ranges with 33/38 references before allocation.

### 4.3 Symbol tables (bucket `ID & 0x3FF`)

Global and local symbol tables have 1,024 buckets keyed by `ID & 0x3FF`, inserting at the head (`c2_symtab_insert` 0x429C08,
`c2_symtab_lookup_id` 0x43903F). `c2_symtab_foreach` 0x42BA7B walks bucket order. Its callers found so far are flag clearing,
EH setup, emission and listing. Codegen dependence on bucket order has not been demonstrated; the 0x400 effects seen so far are
explained by 4.1.

### 4.4 Value numbering

`c2_vn_hash` 0x419F75: `(opcode + (type & 0xFFF)) % 101`, then `(operand_hash + h) % 101` per operand, where operand hashes are
C2 numbers or constant values (`c2_vn_operand_hash` 0x419FC6). New entries go to the head of 101 chains. This depends on C2
numbers, not front-end IDs.

### 4.5 Local register rotation

`regasg_42F35F` assigns registers to local temporaries:

1. take the preference (copy target) if free;
2. otherwise, under the speed option, scan the rotation from the cursor `dword_499898` over EAX, ECX, EDX and take the first free
   one, advancing the cursor;
3. otherwise the full list EAX, ECX, EDX, ESI, EDI, EBX, EBP; then split or spill.

`sub_42A0FA` resets the cursor to EAX once per function, then assigns tuples in linear order. The register of a temporary therefore
depends on how many rotated picks precede it in the function and on operand evaluation order (4.1). This is the "function-wide
EAX/ECX/EDX rotation" also described by Crimson for VC6.

### 4.6 Register assignment order and parameter homes

`c2_global_register_allocation` 0x42AD28 processes live ranges sorted by `c2_lr_insert_by_priority` 0x432156:
descending priority (+0x0C), then a **definition-order key** (+0x40). Only destination bindings (tuple +0x1C) update that key.
`c2_lr_bind_operands_and_mark_def_order` 0x42A685 walks backward within each block: block +0x20, then tuple +0x0C until block +0x1C.
The key retains the last eligible definition encountered in that visitation, not the last forward definition or last use.
In the one-block Rank fixture, keys a=37, b=33, c=29, d=25, e=21 favor the earliest forward definitions.
`tracealloc.py --assignments` keeps the initial cost hook and observes surviving ranges at C2 0x42B1D7,
before `c2_ra_finalize_allocated_tuples` 0x4322FB and pool cleanup.
LoadMission's final constant ranges have new records and smaller reference sets than the initial roots;
their assigned registers do not establish function-wide lifetimes.
In the probe, an ordinary filename parameter added an EBX range. Qualifying only its post-parse read removed that range and preserved the code.
`LoadMission` matched with separate conditional arms. See [live-range splitting](../../msvc-common/patterns-types.md#constant-register-webs-and-live-ranges).

An exact-key tie inserts before existing entries. During the ascending-bitset rebuild (0x4356CC), the higher range number wins.
Initial construction (0x4321E1) instead walks 1,024 buckets and their chains; the numeric shortcut is not universal across bucket wraps.

`c2_lr_build_interference_and_costs` 0x41E1A7 computes the initial priority. It adds a block's accumulated operand cost times
a pressure-count proxy times loop weight; an unreferenced active range carried through a block instead loses the proxy times weight.
The proxy is scratch-set popcount plus local-list length plus marked active-list entries, not the measured peak register pressure.
With mode flag 0x48D020 set, weight is 1 << (block depth + 1); otherwise 1. Benefit (+0x3C) is accumulated separately.
Operand costs depend on instruction folding (0x42F753/0x42FAAE), source load cost (0x42F739) and destination store cost (0x433C5C).
Some folded forms cost zero, so source occurrence counts alone do not predict allocation. A retry path at 0x44DE3C can replace
priority with the minimum candidate priority minus one. These fields also serve temporary roles in other passes.

Ranges that do not fit are split or demoted after pressure analysis (`c2_live_range_pressure` 0x42FC37,
`c2_block_register_pressure` 0x431613), which keeps a value in its home when pressure exceeds the registers available. Some Dune `volatile` hacks emulate such outcomes (a reload from the home or member instead
of a kept register). The source-level cause depends on the individual case.

Before interpreting a range, distinguish different definitions of the same source local.
In `AdjustPalette`, the initial red home store/reload is present at operand binding with the volatile cast and absent without it;
the later scaled-red value still has a named live range. Its priority is not the priority of the missing first extraction.
Holding the pointer-cast syntax, next-free ID and observed named range IDs constant while removing only the qualifier
still removes the operations.
This does not identify the earlier optimization pass or rule out another temporary's allocation in the original.

In a `CreateGlobe` probe, qualifying only the byte stores preserved them while ordinary reads recovered the original DWORD loads.
Reusing the byte lifetime and writing an explicit byte decrement restored DEC CL/AL in place of the shorter DEC ECX/EAX from promoted subtraction.
The full body matched in that probe. The current source needs no `volatile` here. Check byte arithmetic separately at each site.

### 4.7 Frame packing and incoming homes

`c2_frame_pack` 0x436AAE: parameter homes first; a local may reuse an incoming memory home when that home's value is dead, it fits, and it does not interfere.
The parameter value can remain live in a register: both original and rebuilt UpdateBullet keep bullet in ESI while reusing its home.
The packer consumes lowered symbol records, not source declarations directly.
At 0x437808 the record fields are size +20h, weight +34h and frame-bitset index +38h.
Validated traces give Setup's same `unsigned char house` and frontend ID a size of 1 with a fully volatile local,
versus 4 when only its byte store is volatile and its read is ordinary.
The read width and packing inputs change together. See `tracealloc.py --frames`. The inferred IDA view is `VC5_C2SymbolFrameView80`; unknown fields remain explicit.

Other locals go through `c2_frame_place_local` 0x437808: slots are searched newest-first, and a local joins a slot when its size is
at most twice the slot's size and lifetimes do not interfere (the slot grows and weights add); otherwise it gets a new slot.
In a frame without EBP, if any parameter home was reused and raw local bytes reach **0x70**, reuse is undone and the frame repacked. A frame
with EBP keeps the reuse. Function flags +34h & 0x300040 disable parameter homes altogether. Above **0x80** raw bytes,
`c2_frame_density_sort` 0x4498E6 quicksorts slots (middle pivot, unstable) by `1000 * weight / size`. These are exactly the rules and
thresholds of [Crimson's frame model](crimson-c2/allocation.md#4-sharing-density-sorting-and-parameter-homes), so its slot-order
replay method applies to VC5: the packer orders by weights and lifetimes, without a direct front-end-ID key. Upstream changes can still affect those inputs.

The candidate list the packer walks (`dword_49B30C`, linked at +44/+48) is kept sorted by `sub_42F215` 0x42F215 as references are
seen: by size (+32) ascending, then by accumulated weight (+52) descending (an item bubbles forward when a reference adds weight);
a new item is appended at the end of its size group. Updates pass strictly lower-weight predecessors and stop at equal-or-greater ones.
Equal final weights retain incremental history, not necessarily first-reference order: A,A,B,B,B,A ends B before A at weight3 each.
Offsets follow the final slot order (0x46E689 for EBP frames): without EBP the first slot has the lowest address, with EBP the highest.
The weights come from `sub_42BE18` 0x42BE18: it walks the live tuples (+9 bit 0) block by block and adds **1 per
operand reference** to each frame-resident symbol (direct, or as the base of an indirect operand, and inside call argument lists);
loop depth does not weigh. The three measured UpdateIconImage declaration orders leave the optimized object identical;
there is no direct declaration-order key in this frame list. Two same-size locals that swap slots differ in their reference counts in the optimized IL (a copy kept or
propagated away, a reload, a value recomputed instead of reused) or, when tied, in the history of weight increments and list movement.

`ws slots dune2000 MODULE [FUNCTION] --worker NAME` traces and replays all of this. Over the 51 VC5 C++ units of Dune 2000 at 1dff4861, each of the 812
functions with packed locals replays exactly. With FUNCTION it also infers where retail keeps each local.

**Weight history and the density sort.** `toolkit/vc5il/traceweights.py` records every 0x42F215 request of
0x42BE18 with its tuple opcode, operand role and source line (tuple +10h low word is the line relative to the function's COFF `.bf`
line, which is 1; the high word holds flags). It replays the list update and the density sort and fails if either differs from the observed state.
- 0x42BE18 walks blocks in their final layout order, not in source order. Error and return blocks moved to the end of the function are counted last.
  Among equal-weight items of one size, the item that reaches the final weight first stays ahead.
- The density sort is a K&R quicksort: it swaps the middle element to the front and moves entries with a strictly greater
  `1000*weight/size`. For equal densities, the result depends on the whole pre-sort slot sequence, not only on the two tied slots.
  In GetNetMessage, 33 single transpositions of the pre-sort table each swap the tied `from`/`event` slots and leave every other
  slot in place. The `event`/`from` list tie (requests #73 and #74 in the same return block) is only one of them.
  A frame tie therefore does not identify a deciding reference unless the rest of the pre-sort table is known to match.
- Density uses the lowered byte size, not the aligned frame span. GameLoop's `char timeoutMenu[52]` (weight 6) has density 115,
  below `order` at 119. Declared as `[50]`, it keeps the reference's 52-byte span, gets density 120, and every frame offset matches.
- Shared-slot weights add. If a candidate drops out of the frame, the shared slot can move. In HandleGameLoopEvents, without the
  `placeY` byte home the `radarMarginY` slot has weight 11, not 14, and the whole frame order matches the reference.

### 4.8 Instruction scheduling (DAG list scheduler)

`c2_pass25_417450` schedules each block twice (before register allocation, and again after lowering). It builds a dependence DAG,
then `sub_43BE83` 0x43BE83 gives every node a **height** (+52: longest latency-weighted path to the block end, + 1) and a priority
(+40/+44) = sum of `value << weight` (`sub_43C93D`, negative weights shift right) over: height, a successor count (+34) and flag
bits of +57 (bits 3–6; bit 6 only for a memory destination). The weights come from a per-CPU table chosen in `sub_43DE40`
0x43DE40 (`/G5`, the Dune build, uses index 2: before allocation height `<< 13`, successor count `>> 5`, bits 5 and 6 `<< 16`,
bits 3 and 4 `>> 1`; after allocation bit 6 is dropped and bit 5 is `<< 15`). The ready list (`sub_43CA68` 0x43CA68) is sorted by
priority descending, then **+54 ascending (position in the IL)**; `sub_43C94D` 0x43C94D runs cycles and `sub_43CAF6` issues up to
two nodes per cycle (U/V pairing). The ready-list comparison has no direct front-end-ID key. Upstream ID-sensitive tree order,
allocation and DAG construction can still change its inputs. A schedule residual can come from DAG shape (which value feeds a longer chain, extra or missing dependences, memory ordering) and, on equal priority, from
statement order in the source.


### 4.9 Dead-definition pruning precedes allocation

`c2_globdf_transfer_and_prune_dead_defs` 0x404BA4 removes an unused tracked destination when
`c2_ir_has_required_effects` 0x402F4B returns false. It checks liveness, written/killed information and overlapping aliases.
For leaf kinds 1/2/3/4/6, the effect predicate tests +10h bit 40h or +11h bit 08h; selected statements recurse into operands.
Intrinsic kind 17 uses a flag table and whitelist, so do not treat every intrinsic as pure.

In ProcessOrder, both qualifier forms enter pass12 with the same live opcode-305 assignment and frontend ID 43439.
The ordinary destination has no live/written bit and is deleted during round zero, before the second pass11 and before allocation.
The volatile destination differs by bit 40h and survives with an actual effect-test result of one.
Late allocator or frame tuning cannot restore this already deleted definition.
This does not establish original volatile qualification; a source hypothesis must explain the original definition/use or alias history.

`traceir.py` provides bounded early/lower/effects/unlink observations with a mandatory untraced object control.

Discarded expressions can consume different frontend IDs despite identical emitted code.
The measured constructor variants differ by one next-free ID and one later global-load order.
A score that compares relocations by target data (diffzilla's `data-value` criterion) is insufficient protection: compare raw relocation targets too.

The symptom-to-lever table and the matching procedure are in [the VC5 residual toolkit](../id-numbering.md).
