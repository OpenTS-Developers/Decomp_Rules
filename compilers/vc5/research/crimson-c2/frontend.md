# Frontend context, internal IDs, and generated initialization

This is a documentation-only adaptation of Crimson research pinned at `a4c02f0cc4b1fb75bcbc5dc624dcad3bfd30ea66`.
All compiler mechanisms below concern upstream C2 12.00.8966; the frontend-ID study also identifies C1XX 12.00.8964.
Evidence consists of upstream static analysis or reported compiler probes, traces, and comparisons. No captured code was executed here.
**None of this is VC5 or Dune validation.** The local compiler-pattern catalog chiefly concerns a different VC6 build, C2 12.00.8447.
Upstream example names identify research cases, not Dune entities or declarations. Numerical results belong to their recorded snapshots.
“Reported” means the upstream author describes a measurement; “static” means a compiler implementation was read, not independently tested here.
Compiler interventions describe causality experiments. They are neither reconstructed source nor matching credit.

## Frontend IDs record parsing history

Source: [frontend-ids.md](https://github.com/banteg/crimson/blob/a4c02f0cc4b1fb75bcbc5dc624dcad3bfd30ea66/tools/match/c2/compiler/frontend-ids.md).

The upstream account assigns frontend records to a translation-unit-wide C1XX counter; C2 reads those IDs from frontend streams.
Parsing order matters even for unused declarations and unused inline bodies. Ordinary uses do not consume IDs unless they trigger generated entities.
A function retains its first declaration's ID. Later declarations can consume more IDs while leaving that function's identity unchanged.
Parameters precede their function record. Consequently, changing a parameter list can shift later records without moving an earlier declaration.
Reported C++ probes distinguish `f()` from `f(void)` in this accounting, despite their apparently similar role in many scratch sources.
Macros themselves cost no records, but their expanded declarations can. File entries, enumerators, typedefs, members, and body constructs also count.
The measured total for an empty class was eight records; its decomposition into implicit special members and links remains an inference.
Do not treat those counts as a language rule or a general Microsoft ABI. C input and the alternate PCH decoder were outside this study.

Practical use: recover the real include closure, declaration order, overloads, and definition packaging before blaming a local expression.
A matching ID residue cannot authenticate a missing header, original type, source identifier, or game address.

## A real SDK prelude can be a negative control

Source: [tu-prelude.md](https://github.com/banteg/crimson/blob/a4c02f0cc4b1fb75bcbc5dc624dcad3bfd30ea66/tools/match/c2/compiler/tu-prelude.md).

Frontend IDs can enter call/label operand hashes, but a hash matters only after the other ordering criteria tie.
A separate path buckets address constants by frontend ID modulo 64; freeing and recycling their live ranges can affect later allocation ties.
Neither mechanism means that every scheduling discrepancy depends on the translation-unit prelude.
The reported DirectX 8.1 header variants changed frontend IDs substantially but changed neither `player_update` nor `projectile_render` listings.
Uniform offsets were also neutral there. The traces found no relevant call-bearing need/size ties, and the residual keys belonged to other counters.
In a survey of 613 Crimson C++ scratches, only a separate DirectX-version function responded to frontend-ID changes.
That function accepted 58 of 64 string-ID residues. Such a weak condition excluded particular candidates but could not identify an original prelude.
The real `D3DXVECTOR2` operators also supplied no missing alias classes beyond the already-tested equivalent operator bodies.

The SDK experiment bought no residual improvement and introduced header conflicts; adding its include directory also broke many grim.dll scratches.
Keep these counterexamples when considering context effects. A plausible SDK dependency is not evidence that adopting it will improve matching.
Do not transplant the upstream padding experiment or its suggested header changes into production source.

## Distinguish C2 pools from frontend records

Source: [cse-id-push.md](https://github.com/banteg/crimson/blob/a4c02f0cc4b1fb75bcbc5dc624dcad3bfd30ea66/tools/match/c2/compiler/cse-id-push.md).

The CSE model uses `id = C0 + n`: `C0` is the counter at the first CSE allocation, and `n` is expression-slot creation order.
C2's symbol pools draw 32-ID chunks from a shared per-function counter. Separate pool histories therefore interact at chunk boundaries.
`C0` reflects work across the whole function before value numbering, including IL for source that follows the disputed instruction.
By contrast, `n` reflects expressions encountered before the particular slot. A late source change can affect the former without affecting the latter.
The reported temporary-symbol hash depends on ID modulo 1024; a load through a temporary has a different key sensitive to its low two bits.
Thus a whole-chunk baseline shift and a change in preceding slot count need not affect the same sites.
Ordinary temporary reuse, CSE-slot allocation, frontend numbering, and later live-range numbering are not interchangeable explanations.

Reported path-builder probes found some inline-helper rewrites ID-neutral and many pointer-cast or extra-local spellings neutral as well.
Some conversion and constructor shapes moved the chunk baseline without changing instructions, but costs were not simply additive.
Those observations constrain an explanation; they do not authorize dummy locals, casts, or helper variants to manufacture a desired residue.

## CSE slots can survive the code they helped describe

Source: [cse-slot-count.md](https://github.com/banteg/crimson/blob/a4c02f0cc4b1fb75bcbc5dc624dcad3bfd30ea66/tools/match/c2/compiler/cse-slot-count.md).

The upstream static account locates fresh expression-symbol allocation at a CSE insertion after a lookup miss.
Pool E allocates consecutive fresh IDs without taking a free-list record. Freed CSE records can later serve ordinary temporaries, not new CSE slots.
Value numbering visits memory operands and then the computation or compare; plain assignments receive a separate later sweep.
A memory location can therefore consume a slot even though its expression symbol never appears as an explicit IL operand.
In the reported member-store example, the address addition and the location description each created a slot; repeating the same store created none.
A later dead-store removal need not undo earlier numbering. This explains how unchanged final instructions can retain different ordering keys.
Some float-expression parentheses reportedly introduced FROUND slots; many superficially different tests, increments, and casts were slot-neutral.

A diagnostic allocator intervention can isolate the effect of a slot shift from changes in source semantics or generated operations.
Moving only one interval can disturb comparisons against earlier temporaries; moving all slots models a different cause.
These upstream counterfactuals are not source reconstructions. No ID burning, overwritten-store ballast, or artificial rounding is prescribed.
A real source hypothesis must explain the observed operands, evaluation, lifetimes, and any other affected sites together.

## An ID profile bounds an explanation without supplying source

Source: [pu-id-delta-profile.md](https://github.com/banteg/crimson/blob/a4c02f0cc4b1fb75bcbc5dc624dcad3bfd30ea66/tools/match/c2/compiler/pu-id-delta-profile.md).

The reported `player_update` census separates ties that change code from ties whose reversal is invisible after lowering.
Its code-relevant pool-E sites already agreed with the target; a zero shift satisfied the constraints. No missing pool-E step was established.
Other disagreements involved pool-B creation order or squared-local keys, suggesting later records for particular movement and auto-aim roles.
That is a constraint on a candidate explanation, not proof of the original local declarations or a uniform missing-ID offset.
The source variants fixed some local orderings but changed x87 retention, slots, references, or other measured regions. None was accepted as a landing.
The inferred role splits explained only a small part of the missing alias classes, not their full source.

A failed prediction is particularly useful here: adding 100 dead locals did not just add 100 to a later local's ID.
Shared chunk allocation moved that local much farther and shifted `C0`, reversing another temporary-key window.
Record that correction rather than treating a counter as an independent linear knob. Inline-copy free-list history was still unresolved.
Do not adopt the diagnostic inflater, synthetic identity calls, or declaration churn as recovered code, even if one masked score improves.

## Array definitions can explain initialization loops and helpers

Source: [array-constructors.md](https://github.com/banteg/crimson/blob/a4c02f0cc4b1fb75bcbc5dc624dcad3bfd30ea66/tools/match/c2/compiler/array-constructors.md).

Upstream reports exact initializer/thunk reproductions from class-array definitions under its recorded optimization and exception settings.
C1XX requests a vector constructor iterator; C2 can bind its constructor-address argument, inline both layers, and optimize the resulting loop.
A pointer stride plus countdown is therefore compatible with a plain array definition. Generated loops do not prove handwritten loops.
The iterator itself may retain a public COMDAT body even when its calls expand. A surviving body alone does not imply surviving call sites.
With exception handling and a nontrivial destructor, the reported route instead calls CRT exception-aware iterators and registers destruction.
Disabling inlining, moving the constructor out of line, or adding destruction changed the expected shape in the negative controls.
Nested class arrays exposed a recursion guard: an outer expansion could leave the inner iterator call intact.
An empty constructor could eliminate all work, leaving a `ret` that could not distinguish scalar from array initialization by itself.

Constructor boundaries also mattered: flattening one base/derived pair changed store scheduling where two levels reproduced the target.
Treat this as a helper-origin hypothesis to check against initialization, destruction, linkage, and storage evidence, not proof of an original hierarchy.
Generated initializer numbering depends on the actual TU; its private symbols and CRT entries must be accounted for with their owning object.
A class-array definition must not create duplicate backing beside an existing data owner. Folded iterators/helpers receive no duplicate body credit.

## Dead-store forcing did not recover an authentic source form

Source: [qst-dead-store.md](https://github.com/banteg/crimson/blob/a4c02f0cc4b1fb75bcbc5dc624dcad3bfd30ea66/tools/match/c2/compiler/qst-dead-store.md).

The target example retains a pointer calculation, a dead stack store of that pointer, and an immediate overwrite of the same home.
The upstream mechanism demotes a definition after its last read disappears; no later dead-memory-store pass removes the resulting store.
The store also keeps the pointer as a value use, blocking substitution that would otherwise fold the address into field operands.
Plain copies and same-size union views failed to force the older witness: earlier propagation removed them too soon.
Opaque-copy and compiler-state interventions produced diagnostic witnesses, but also left addressing or zero-register residuals.
Artificial alias inflation likewise failed to reproduce the intended triplet and damaged the surrounding code.

Crucially, the note's opening correction supersedes its older exclusivity claims: the home need not be a named local and an opaque copy is not required.
A later plain-comparison witness left an unnamed temporary dead after the final flow-graph rebuild; the artificial guard was not canonical source.
Therefore “no ordinary source can do this” is not supported by the retained history. A failed forcing search excludes only the tried explanations.
Do not add volatile, memcpy, redundant guards, or pointer rebasing to imitate this artifact without independent behavioral/source evidence.

## Residual maps separate mechanisms; masks do not certify equivalence

Source: [pr-residual-map.md](https://github.com/banteg/crimson/blob/a4c02f0cc4b1fb75bcbc5dc624dcad3bfd30ea66/tools/match/c2/compiler/pr-residual-map.md).

The projectile example classifies regions by labels, scratch registers, stack displacements, saved registers, order, movement, and unmatched code.
Its frame work connected slot membership and weight to variable scope and whole-object copies; equal-density order depended on the entire unstable sort.
That is more informative than respelling declarations until one slot happens to move. The complete mapped frame still left non-frame residuals.
Masking both stack operands can hide a swap of different values. Check reaching definitions and relocation-aware operands before accepting a paired line.
Keep historical verdicts dated: the opening follow-ups supersede the map's unknown alpha-wrapper status and earlier K6–K9 explanations.
Later diagnostic padding reportedly reached byte exactness, but the constructs supplying extra reader IL remained unknown.
That result diagnoses sensitivity; it does not recover authentic padding, parentheses, or source declarations for adoption.

## Frame and data-flow evidence outrank a convenient aggregate score

Source: [pu-residual-map.md](https://github.com/banteg/crimson/blob/a4c02f0cc4b1fb75bcbc5dc624dcad3bfd30ea66/tools/match/c2/compiler/pu-residual-map.md).

The player example found that an equal frame size concealed different slot contents and several overly merged source roles.
Normalizing ESP references to a fixed frame bottom separated changing push depth from genuinely different homes.
Role splits improved masked comparisons while a raw sequence matcher paired a repeated block with the wrong arm and reported a regression.
Neither raw nor masked scores replace a region-level check of values, references, side effects, and lifetimes.
Alias-collapse interventions exposed candidate mechanisms but grew the frame, changed other code, and sometimes introduced reference mismatches.
Compare such probes with their own diagnostic baseline; never count their result as a source match or evidence of an original declaration.
For local work, retain the source hypothesis, counterexample, measured region, and unresolved verdict. Stop when only score-driven churn remains.
No compiler-internal record, inferred pool index, or Crimson target VA establishes a Dune type, owner, bound, or original address.
