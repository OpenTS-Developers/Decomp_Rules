# Optimisation fingerprints from Crimson's C2 research

This is a practical adaptation of banteg/crimson research pinned to commit
`a4c02f0cc4b1fb75bcbc5dc624dcad3bfd30ea66`, for **C2.DLL 12.00.8966**. It is not a replacement for
[compiler-patterns](../../rules.md), a compiler specification, or evidence about the Dune executable.
The [VC5 loop tests](../../../msvc-common/patterns-control-flow.md#signed-pointer-end-tests-come-from-index-loops) also confirm the indexed walk in section 7.
Keep the thresholds here separate from those for C2 12.00.8447.

The captured upstream Markdown was read as untrusted research data. No upstream scripts, compiler hooks, probes or binaries were run for this adaptation.
Compiler addresses below are VAs in that upstream C2 image, not game addresses. Exact pinned links accompany each topic.

Evidence labels used here:
- **Static:** upstream disassembly/HLIL reading; this does not mean a dynamic test succeeded.
- **Upstream trace/probe:** upstream reports compiler traces or compiled controls, generally with whole-COFF preservation/replay checks.
- **Hypothesis:** inferred mechanism or source attribution not established by the reported observation.
- **Negative:** a tested spelling or explanation failed; its scope remains the tested configuration.

Unless narrowed below, numerical limits describe this C2 build and the cited flag path only. `/O2` enables `/Og` and `/Ot` in these notes;
`/O1` includes `/Og` without `/Ot`. Many probes used `/O2 /GB`; explicitly `/G5` results are identified where relevant.
An upstream byte-exact result establishes one working source shape, not the original source or a rule for another translation unit.

For a local experiment, preserve calls, evaluation order, widths, zero-trip behavior, stores, aliasing and lifetimes. FP algebra may change NaNs,
signed zero, exceptions, intermediate precision and rounding. A codeless marker is not proof that removing it is behavior-neutral.
Use evidenced loops/helpers/aggregates, not artificial ballast, symbol-ID padding, arbitrary goto, semantic changes or shared-header churn for a score.

## Pipeline and ordinary expressions
### 1. Identify the optimisation path before interpreting layout

- **Fingerprint:** source-like block order without rotation versus reordered blocks, derived cursors and late tail sharing.
- **Mechanism:** the upstream static driver map places CFG/alias analysis, loop preparation, tree simplification and global optimisation before lowering.
  With `/Og` absent, that early path is substantially reduced; late cleanup still exists, so this is not a claim of wholly unoptimised output.
- **Natural experiment:** compare an independently evidenced build profile and a small structured loop with/without `/Og`, without changing its body.
- **Evidence:** Static. The reported `/Oa` fallback above 10,000 real tuples and default `-Loop#` limit of 100 blocks are build-specific internals.
- **Limits:** those are tuple/block counts, not source lines or assembly instruction counts. Do not tune source bulk to cross a threshold.
  Later trace-based corrections to IV eligibility and forward propagation take precedence over the broad static summaries.
- **Pinned source:**
  https://github.com/banteg/crimson/blob/a4c02f0cc4b1fb75bcbc5dc624dcad3bfd30ea66/tools/match/c2/compiler/optimizer.md

### 2. Integer expression respellings often canonicalise

- **Fingerprint:** parentheses, constant placement and single-use locals fail to change integer add/multiply/bitwise chains.
- **Mechanism:** the tree pass flattens eligible commutative chains, sorts by unsigned descending `need<<24 | size<<16 | hash16`, then emits a
  left-deep tree. Integer subtraction can pass through addition of a negated operand. Stable ties retain the incoming operand order.
- **Natural experiment:** compare a direct expression with a meaningful single-use intermediate; inspect whether propagation actually removes it.
- **Evidence:** Static for the broad algebra/pass map; upstream traces support the packed-key mechanism at specific call, address and FP sites.
- **Limits:** signed overflow, narrowing and side effects constrain equivalence. Constants sort last, but IDs are internal tie-break inputs, not source knobs.
  A retained variable, call, aliasing access or loop boundary can prevent convergence. Do not generalise integer flattening to FP grouping.
- **Pinned source:**
  https://github.com/banteg/crimson/blob/a4c02f0cc4b1fb75bcbc5dc624dcad3bfd30ea66/tools/match/c2/compiler/optimizer.md

### 3. Single-use definitions can move; aggregate siblings can pin them

- **Fingerprint:** a float computed early moves into a later argument, or instead leaves an early `fstp` followed by a memory push.
- **Mechanism:** propagation needs a matching single reaching def/use, last-use eligibility, valid dominance/loop placement and conflict-free ranges.
  Pending state is tracked by parent symbol: a sibling-field store can kill another field's pending def. `/Op` blocks float propagation here.
- **Natural experiment:** compare a supported scalar local with use of an existing aggregate field when the original frame and consumers support that reuse.
- **Evidence:** Static refusal map plus upstream traces. Fire Cough's aggregate spelling retained the early heading and its store/reload.
- **Limits / negative:** the exact aggregate refusal remained untraced; it could involve alias kills or last-use marking. That spelling still gave Y/X loads
  rather than the target X/Y/`fxch`. A multi-def name or call-argument position alone did not pin the heading; call kills have registered-def exceptions.
- **Pinned sources:**
  https://github.com/banteg/crimson/blob/a4c02f0cc4b1fb75bcbc5dc624dcad3bfd30ea66/tools/match/c2/compiler/pu-firecough-heading.md
  https://github.com/banteg/crimson/blob/a4c02f0cc4b1fb75bcbc5dc624dcad3bfd30ea66/tools/match/c2/compiler/optimizer.md

### 4. Call evaluation order is distinct from compare operand order

- **Fingerprint:** swapping `f(local) == f(global)` reverses the compare direction but not which call executes first.
- **Mechanism:** compare IL is reorderable for subtree evaluation but is not a commutative-sort opcode. The greater packed-cost subtree can execute first
  while logical operand positions remain intact. Equal-shape calls can be ordered by a wrapping 16-bit hash containing a TU-wide callee record ID.
- **Natural experiment:** compare plausible nested expressions with explicit result statements only when actual target call order supports the sequencing.
- **Evidence:** Upstream trace/probe; the post-globopt tree pass made the final choice, including tested hash-wrap boundaries.
- **Limits / negative:** local IDs follow first IL reference, not declaration order. A pointer borrow folded back; volatile altered other code.
  This is not permission to reorder side-effecting calls or pad declarations/enumerators to reach a hash window.
- **Pinned source:**
  https://github.com/banteg/crimson/blob/a4c02f0cc4b1fb75bcbc5dc624dcad3bfd30ea66/tools/match/c2/compiler/call-operand-order.md

### 5. Address operand rank can change only the SIB byte

- **Fingerprint:** the same loaded bank and offset occupy opposite base/index roles in an unscaled `[a+b+disp]` address.
- **Mechanism:** sorted sum order feeds address selection. A load based on an expression inherits that tree's cost; a load through a leaf/CSE owner uses
  a leaf key. Earlier available address arithmetic can therefore change rank although both paths later fold into the same pointer load.
- **Natural experiment:** compare evidenced repeated member access with a meaningful cached pointer; check availability on every predecessor and redefinitions.
- **Evidence:** Upstream preserving traces and compiled address-order controls, with static key derivation.
- **Limits:** rank depends on operand kind and the last relevant sort. Later-created sums can have stale/zero keys. Scale/encoding constraints also matter.
  The reported pure-address survival across calls is narrower than general memory-value CSE; it does not authorise caching mutable loads across calls.
- **Pinned source:**
  https://github.com/banteg/crimson/blob/a4c02f0cc4b1fb75bcbc5dc624dcad3bfd30ea66/tools/match/c2/compiler/sib-operand-order.md

### 6. Lowering can explain width, arithmetic and branchless differences

- **Fingerprint:** `lea` chains versus `imul`, magic division versus `idiv`, `movzx` versus zero-and-byte-load, or `sbb`/`setcc` selection.
- **Mechanism:** lowering has separate `/Og`, `/Ot` and CPU gates. Constant division's magic-multiply path requires `/Og /Ot`; non-power-of-two modulo
  does not use that path. Two-address ties and address folding also choose destructive add versus a new-address `lea`.
- **Natural experiment:** keep the evidenced arithmetic and declared signedness, then compare the supported build flags before inventing shifts or bit tricks.
- **Evidence:** Static reading, with confidence varying by helper. Multiply decomposition has CPU-dependent budgets; they are not universal cost rules.
- **Limits:** signed division needs truncation-toward-zero corrections. Powers of two have separate lowering. Branchless diamonds require suitable pure arms;
  side effects are not interchangeable with arithmetic selection. Read-modify-write instructions do not uniquely establish compound-assignment source.
- **Pinned source:**
  https://github.com/banteg/crimson/blob/a4c02f0cc4b1fb75bcbc5dc624dcad3bfd30ea66/tools/match/c2/compiler/lowering.md

## Loops, induction variables and guards

### 7. Pointer walks need not be source cursors

- **Fingerprint:** an indexed array loop becomes a biased pointer increment and a signed pointer-looking bound compare.
- **Mechanism:** SR creates derived IVs from index arithmetic; later compare replacement preserves the original compare's signedness. A constant bound can
  fold into an address limit, after which dead-index cleanup removes an otherwise unused counter. An ordinary source loop can explain the whole shape.
- **Natural experiment:** test `for (i = 0; i < N; ++i)` with the evidenced indexed accesses before copying decompiler pointer-to-int comparisons.
- **Evidence:** Upstream trace/probe, correcting the broad static pipeline account. Additional `break`/`return` exits did **not** disable SR/merge/LTR.
- **Limits:** extra exits remove the trip count and thus countdown/final-value/empty-loop/idiom opportunities. Variable bounds may retain the index;
  a non-address index use, live-out value or byte stride can also keep it. The cited small-loop budget is necessary context, not sufficient eligibility.
- **Pinned sources:**
  https://github.com/banteg/crimson/blob/a4c02f0cc4b1fb75bcbc5dc624dcad3bfd30ea66/tools/match/c2/compiler/strength-reduction.md
  https://github.com/banteg/crimson/blob/a4c02f0cc4b1fb75bcbc5dc624dcad3bfd30ea66/tools/match/c2/compiler/optimizer.md

### 8. A field-biased cursor is a merge result, not a field declaration

- **Fingerprint:** one surviving cursor addresses earlier fields with negative displacements and later fields with positive ones.
- **Mechanism:** SR's LIFO candidates create inits in reverse last-occurrence order, round by round. Merge starts from the last init; reverse-order
  challengers win ties, and the survivor accumulates redirected uses. With several IVs, the individually most-read field need not win.
- **Natural experiment:** compare direct indexed reads with an evidenced pointer/reference to a real subobject, preserving all reads and call boundaries.
- **Evidence:** Upstream traces, replay and predicted compiles. A named field-address local can add a later-round candidate; heavy use can keep that anchor.
- **Limits / negative:** count surviving IL uses, not source mentions. CSE and evaluation order matter. By-value copies added work; a whole-record pointer
  or a fabricated field block did not reproduce the same anchor. “Second field wins” applies only to the restricted equal-use example, not generally.
- **Pinned sources:**
  https://github.com/banteg/crimson/blob/a4c02f0cc4b1fb75bcbc5dc624dcad3bfd30ea66/tools/match/c2/compiler/strength-reduction.md
  https://github.com/banteg/crimson/blob/a4c02f0cc4b1fb75bcbc5dc624dcad3bfd30ea66/tools/match/c2/compiler/iv-anchor-examples.md

### 9. Explicit cursors participate differently from derived ones

- **Fingerprint:** a hand cursor loses its base anchor and needs `lea` adjustment for the bound, while an index-loop variant matches the target loop.
- **Mechanism:** merge creates temporary pseudo-inits for eligible basic IVs at the preheader start, making them late challengers. Pairing also requires
  compatible types, equal step/update block/opcode and a foldable init difference. Variable bases and distinct globals can leave separate chains.
- **Natural experiment:** compare an evidenced indexed traversal plus subobject borrow with the explicit cursor, rather than adding dummy cursor uses.
- **Evidence:** Upstream trace/probe and corrected replay. The reported player scan matched locally even when its whole-function textual score fell.
- **Limits / negative:** reference versus pointer and several declaration placements were neutral; other placements changed the anchor. Label-offset drift can
  explain score loss, but does not excuse remaining frame/operand errors. Live-after-loop exclusions and one merge flag were not fully replay-modelled.
- **Pinned source:**
  https://github.com/banteg/crimson/blob/a4c02f0cc4b1fb75bcbc5dc624dcad3bfd30ea66/tools/match/c2/compiler/iv-cursor-merge.md

### 10. Guard placement affects allocation outside the loop

- **Fingerprint:** an address init appears after the zero-trip guard, and unrelated values change registers.
- **Mechanism:** rotation leaves user pre-loop statements before the copied test. SR appends generated inits to the preheader; reanalysis adds an empty
  preheader after the now-nonempty init block. That extra block changes live-range scoring, not just the cursor's visible placement.
- **Natural experiment:** test a supported top-tested loop against an explicit nonempty guard plus do-loop; retain whether each init executes on zero trips.
- **Evidence:** Upstream traces on `/O2 /G5`. Allocator-state interventions showed sufficiency only; they were not recovered source spellings.
- **Limits:** the effect depends on competing ranges throughout the function. A user IV can itself be merged/rebuilt and move behind the guard.
  Do not infer an inline-helper boundary from delayed saves or an init alone, and do not imitate patched allocator priorities in source.
- **Pinned source:**
  https://github.com/banteg/crimson/blob/a4c02f0cc4b1fb75bcbc5dc624dcad3bfd30ea66/tools/match/c2/compiler/guard-placement.md

### 11. A plain for-loop can explain a guarded countdown and hoisted conversion

- **Fingerprint:** bound test, then `__ftol`, then a `dec`/`jne` loop; an added source guard unexpectedly leaves two tests.
- **Mechanism:** rotation supplies the entry test, invariant motion places a body conversion behind it, and countdown conversion removes an unused index.
  Reported guard folding depended on the same ordered operand pair and an implied relation, not arbitrary mathematically equivalent comparisons.
- **Natural experiment:** keep the conversion in an ordinary loop body if zero iterations must avoid it; compare that with the manually hoisted spelling.
- **Evidence:** Upstream exact compiled control and IV trace. `count > 0` versus generated `0 < count` retained a retest in the reported controls.
- **Limits / negative:** postdecrement changed updates; manually hoisting the conversion executed it too early. A call did not destroy the tested guard fact,
  refuting the proposed blanket full-CSE-kill explanation. The precise folding routine remained open; this is not a general relation-solving guarantee.
- **Pinned source:**
  https://github.com/banteg/crimson/blob/a4c02f0cc4b1fb75bcbc5dc624dcad3bfd30ea66/tools/match/c2/compiler/plain-float-sources.md

## Threading, shared tails and late layout

### 12. Constant stores can bypass a test that remains for other paths

- **Fingerprint:** several constant stores jump past a float test, while an unknown-value path still executes that test.
- **Mechanism:** value threading clones a reachable compare, substitutes available copies and redirects decided edges. Under `/Ot`, a fall-through can gain
  a machine jump. Later block movement can make the test appear displaced rather than removed.
- **Natural experiment:** swap then/else orientation with an exact logical complement when valid, keeping the arm selected by the constants first.
- **Evidence:** Upstream preserving traces and probes. Double constants and earlier address-taking did not by themselves prevent threading.
- **Limits / negative:** variable stores and volatile reads blocked the tested folds. The double result corrects an overbroad reading of constant-propagation
  restrictions. NaNs forbid replacing `!(x == c)` with an ordered comparison such as `x < c || x > c` without domain proof.
- **Pinned source:**
  https://github.com/banteg/crimson/blob/a4c02f0cc4b1fb75bcbc5dc624dcad3bfd30ea66/tools/match/c2/compiler/value-threading.md

### 13. Moved cold arms require an actual skip-jump shape

- **Fingerprint:** a rule or arm sits after a loop backedge or return although structured source places it earlier.
- **Mechanism:** mover loop 1 requires a forward unconditional skip jump, a following label and an unconditional transfer immediately before its target.
  Threaded exits can supply the skip. Ordinary source control uses ordinary branch IL; EH/no-return edges carry different restrictions.
- **Natural experiment:** compare supported flat rule chains and nested alternatives, preserving short-circuit reads, rule precedence and rejection effects.
- **Evidence:** Upstream branch traces/probes; equality-key sandwiches produced predicted moves. A no-return exit can satisfy the target-predecessor gate.
- **Limits / negative:** a simple else-return/continue did not guarantee movement because early join merging removed the needed jump. An undecided leading
  test blocked the sandwich. Do not add goto, `noreturn`, `__assume(0)` or reorder observable tests merely to make the gate pass.
- **Pinned sources:**
  https://github.com/banteg/crimson/blob/a4c02f0cc4b1fb75bcbc5dc624dcad3bfd30ea66/tools/match/c2/compiler/branch-variants.md
  https://github.com/banteg/crimson/blob/a4c02f0cc4b1fb75bcbc5dc624dcad3bfd30ea66/tools/match/c2/compiler/layout.md

### 14. Repeated argument builds can share only the call

- **Fingerprint:** each arm has its own argument loads/pushes, in different scratch registers, but both reach one call.
- **Mechanism:** cross-jumping into a fall-in path compares allocated tuples backward and has no size threshold. Different allocated push operands stop
  the common suffix at the call/cleanup. Upstream `/Ot` local-register rotation explained why independently allocated builds differed.
- **Natural experiment:** put the evidenced call and its argument construction in each arm rather than forcing a shared call with preselected arguments.
- **Evidence:** Upstream jump-optimiser traces and compiles. Modulo-three rotation controls supported the explanation for the tested EAX/ECX/EDX picks.
- **Limits / negative:** those extra-copy controls changed program behavior and are diagnostic evidence only. Do not insert them. x87 values, globals and
  preferred-register allocations are not interchangeable rotation picks; the paper's local “call always merges” is not a guarantee for arbitrary arms.
- **Pinned source:**
  https://github.com/banteg/crimson/blob/a4c02f0cc4b1fb75bcbc5dc624dcad3bfd30ea66/tools/match/c2/compiler/arm-local-builds.md

### 15. Identical arm registers can indicate cloning after allocation

- **Fingerprint:** a short identical statement appears in both arms with the same registers, yet allocating two source copies introduces rotation drift.
- **Mechanism:** mover loop 2 can clone an already allocated join block, preserving its registers without another allocation pick. Its duplication budget
  includes the terminator: at most 20 encoded bytes under `/Ot`, versus 2 without `/Ot`, in this static map.
- **Natural experiment:** write one supported common statement after the if/else and inspect whether late duplication creates the observed copies.
- **Evidence:** Static clone path plus upstream before/after traces and byte-exact example; the duplicate event itself was not directly hooked.
- **Limits / negative:** a 26-byte join control stayed shared where the 14-byte example duplicated. Before-allocation copies are a different mechanism.
  A scheduling window can merge after labels disappear, so a store interleaved into the final call setup does not prove that source order.
- **Pinned sources:**
  https://github.com/banteg/crimson/blob/a4c02f0cc4b1fb75bcbc5dc624dcad3bfd30ea66/tools/match/c2/compiler/tail-merge-rotation.md
  https://github.com/banteg/crimson/blob/a4c02f0cc4b1fb75bcbc5dc624dcad3bfd30ea66/tools/match/c2/compiler/layout.md

### 16. Cross-jump direction and the exact-20 trap need separate diagnosis

- **Fingerprint:** one arm jumps backward into another's FP tail, or an apparently larger common suffix refuses to merge.
- **Mechanism:** label-reference order selects the survivor. Prepending and whole-list retargeting can reverse groups. Under `/Ot`, pair cross-jumping
  uses an early-stopping encoded-size accumulation plus counters; landing exactly on 20 can refuse a partial match even when more matching code exists.
- **Natural experiment:** compare evidenced flat rules, else-if or shared-tail placement; inspect actual jump targets and where register/symbol equality stops.
- **Evidence:** Upstream pair/length traces and probes. The aim case was cross-jumping, not block movement; a switch got the direction but added a table.
- **Limits / negative:** whole-block matching, tail sinking and fall-in cross-jumping have different rules. A weapon-tail witness got the desired merge but
  added a frame slot or lost held FP lanes; its source remained unresolved. Do not “fix” it with fabricated storage or count all suffix bytes naively.
- **Pinned sources:**
  https://github.com/banteg/crimson/blob/a4c02f0cc4b1fb75bcbc5dc624dcad3bfd30ea66/tools/match/c2/compiler/aim-chain-mover.md
  https://github.com/banteg/crimson/blob/a4c02f0cc4b1fb75bcbc5dc624dcad3bfd30ea66/tools/match/c2/compiler/weapon-arm-schedule.md

## x87 order, codeless nodes and natural float source

### 17. Separate x87 stack order from integer scheduling

- **Fingerprint:** pushes/stores move around an unchanged FP arithmetic chain; an apparent one-instruction discrepancy shifts many later integer placements.
- **Mechanism:** the reported scheduler runs with `fp_mode=0`. ST-writing x87 tuples share dependencies and retain order; integer tuples and codeless
  FROUND nodes can interleave. Read-only x87 users such as `fst` and `fcom` can reorder. Windows end at branches/labels/switches or 81 total nodes.
- **Natural experiment:** restore supported inline helper/parameter lifetimes, then compare pre-schedule x87 order separately from final integer placement.
- **Evidence:** Static plus upstream traces across four substantial functions; no ST-writing pair changed order in that corpus.
- **Limits:** calls are barriers inside a window, not window terminators. Pseudo-nodes and later-deleted moves count, so final assembly alone cannot count
  the cap. `/G5` priorities, pairing and latencies do not transfer to another CPU profile; the unused FP-mode path is not an explanation for observed output.
- **Pinned sources:**
  https://github.com/banteg/crimson/blob/a4c02f0cc4b1fb75bcbc5dc624dcad3bfd30ea66/tools/match/c2/compiler/x87-scheduling.md
  https://github.com/banteg/crimson/blob/a4c02f0cc4b1fb75bcbc5dc624dcad3bfd30ea66/tools/match/c2/compiler/layout.md

### 18. Parentheses can leave codeless scheduling nodes

- **Fingerprint:** identical visible FP arithmetic has different integer-store order, even in a window shorter than 81 nodes.
- **Mechanism:** upstream C++ probes found one FROUND per parenthesised non-leaf float/double expression level. It can interrupt chain flattening and
  occupy an issue cycle despite emitting no bytes on the tested non-`/Op` path. Single-use float propagation supplies another marker source.
- **Natural experiment:** compare plausible expression grouping or a genuine intermediate, checking arithmetic precision and generated marker placement.
- **Evidence:** Upstream trace/probe. The weapon Y-lane marker changed nearby color-store readiness/order without changing the x87 write sequence.
- **Limits / negative:** the cast itself was not the cause: functional/static casts lacked the parenthesis marker, leaf/integer parentheses gave none.
  Adding an X-lane marker broke the tested schedule. C1XX's producer was inferred, plain C untested; do not pad parentheses as timing ballast.
- **Pinned sources:**
  https://github.com/banteg/crimson/blob/a4c02f0cc4b1fb75bcbc5dc624dcad3bfd30ea66/tools/match/c2/compiler/codeless-tuples.md
  https://github.com/banteg/crimson/blob/a4c02f0cc4b1fb75bcbc5dc624dcad3bfd30ea66/tools/match/c2/compiler/weapon-arm-schedule.md

### 19. FP factor order depends on operand representation and record creation

- **Fingerprint:** a member multiplier moves first/last after an unrelated edit, or vector-scale lanes differ between memory-first and stack-first forms.
- **Mechanism:** a post-globopt field leaf can rank by address-owner ID modulo four; inline-copy memory bases have other hash residues. Scalarised part
  records may be created by the reader, inliner or globopt. Inline formals can reuse freed IDs, so “all inline copies get later IDs” is false.
- **Natural experiment:** restore supported vector operators/subobject contracts or meaningful scalar factors; compare component access only when evidenced.
- **Evidence:** Upstream preserving sort/part-origin traces and predicted compiles. Grouping separated product chains, but was not proof of original spelling.
- **Limits / negative:** a stack operand can hide sort order; the dying final scale lane can look identical either way. Named scales and expression
  actuals have different representation. Record-creation gaps are not missing authored locals. Do not add dead locals or header declarations to steer rank.
- **Pinned sources:**
  https://github.com/banteg/crimson/blob/a4c02f0cc4b1fb75bcbc5dc624dcad3bfd30ea66/tools/match/c2/compiler/pu-factor-order.md
  https://github.com/banteg/crimson/blob/a4c02f0cc4b1fb75bcbc5dc624dcad3bfd30ea66/tools/match/c2/compiler/scale-operand-rank.md

### 20. A retained double or memcpy may have different natural explanations

- **Fingerprint:** two stores share one loaded x87 value; replacing a double intermediate with a direct float assignment produces integer copies instead.
- **Mechanism:** a meaningful single-use float can propagate with FROUND and retain the shared x87 value. A separate four-byte `memcpy` case instead
  behaved as an integer-class scalar copy; plain float/field copies did not reproduce its register-held lifetime.
- **Natural experiment:** test a single-use float whose consumer then feeds the next operation, rather than automatically preserving a double-only workaround.
- **Evidence:** Upstream exact compiles/traces for two float replacements. Success depended on surrounding use counts; one tie-break mechanism was inferred.
- **Limits / negative:** twice-read floats and direct assignments failed; whole-aggregate copies brought an unwanted partner lane. No plain replacement for
  the label memcpy was found. Retain a justified unresolved spelling instead of inventing union/punning storage or declaring all doubles unnecessary.
- **Pinned source:**
  https://github.com/banteg/crimson/blob/a4c02f0cc4b1fb75bcbc5dc624dcad3bfd30ea66/tools/match/c2/compiler/plain-float-sources.md
