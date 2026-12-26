---
name: workflow
description: Load for any reconstruction or matching task on a function or module, to establish the target, read the original, run experiments and record results.
---

# Reconstruction and matching workflow

## Establish the target

Record the original image hash, version, image base, target RVA, current name, exact linkage name when known, and source module. Verify that the IDA database and reference objects belong to that image. Keep VA, RVA, file offset, and object-section offset distinct.

Read the current implementation and its immediate callers/callees. Search the same module, class, API use and existing helper definitions.
Check the recorded evidence before changing a behavioral correction. Consult Git history only when requested.

For a new project, establish the build profile before matching (see [build profile](../build-profile/SKILL.md)). For an existing target, compile the affected translation unit and obtain a fresh baseline. A partial build verifies that unit's compilation; it does not establish that the project links.

## Read the original

1. Read pseudocode for an initial model, then disassembly for the actual branches, calls, and operands.
2. Inspect switch tables, function chunks, shared tails, exceptional exits, and data referenced by the function. Do not assume a contiguous function end owns all intervening storage.
3. Verify parameter passing, return-value use, member offsets, access widths, signed/unsigned conditions, and stack-slot reuse.
4. Recover likely inlines from the source and repeated patterns. Check a helper's out-of-line body and all relevant inline sites.
5. Write a brief behavior account covering successful, failed, empty, and boundary cases. State unresolved assumptions.

For a behavior-sensitive loop, trace one ordinary iteration, the skip/continue path, exhaustion, and the last iteration. For a buffer operation, trace source and destination positions independently, including clipping and row transitions.

## Audit and repair the reference

Apply [the export-repair procedure](../export-repair/SKILL.md) to the assigned functions, tables, data and reference fields. Fix proven canonical metadata defects and verify a fresh immutable export before changing correct source to accommodate a broken reference. Record source improvements separately from extraction corrections. Existing relocation verification does not detect omitted call relocations; check operand coverage too.

## Diagnose the comparison

Keep a full-operand diff and refresh it after each rebuild. Establish which object is original: a tool's `base` or left column is not inherently the original.

Triage in this order:

| Difference | First checks |
| --- | --- |
| Missing or unexpectedly unpaired function | Actual symbol kind, linkage name, reference extraction, comparison coverage |
| Large missing/extra region | Missing path or call, moved block, inline expansion, cleanup/destructor copy |
| Frame-size difference | Saved registers, spills, aggregate sizes, temporary pooling, parameter-slot reuse |
| Repeated call/inline differences | Helper boundary, nested depth, pre-optimization source weight, per-file flags |
| Whole-function register rotation | First live-range divergence, missing snapshot, extra alias, constructor/assignment shape |
| Operand-only difference | Full constants, signedness, field offsets, receivers, relocation targets/addends, branch destinations |
| Small encoding/size difference | Short/near branches, disp8/disp32, padding, register-dependent encoding |

A size delta is a clue, not a verdict: fewer bytes can mean missing behavior or better temporary pooling; more bytes can come entirely from wider displacement encodings.

For a context-sensitive frame, allocation, operand-order or layout residual, consult the
[Crimson backend symptom index](../../compilers/vc5/research/crimson-c2/README.md#choose-a-topic-from-the-mismatch).
Record the upstream evidence class and unproved target applicability before probing. A first differing compiler snapshot is an observation,
not necessarily the causal decision; ordinary checked source experiments remain the default, not a requirement to port its tracer.

## Run an experiment

Write down the fingerprint, proposed original source shape, expected effect, and affected functions. Test one uncertain change per rebuild. Independent corrections can be grouped when their effects remain attributable.

Compile using the established profile. Recompare the target and affected neighbors. Read the new operands, sizes, frame, and instruction counts; a higher score alone is insufficient.

Revert only your failed experiment. Preserve concurrent user changes. Check the evidence before reverting a behavioral correction.
Try other spellings of the correct semantics.

The goal is a full match of every function in natural source. An idea that failed before may be tried again when the notes suggest a promising variation;
read them first, so that you do not repeat the same experiment. Set a limit for each residual, and move on when no evidence-led idea is left.
Do not publish a reference change while someone else's comparison depends on the current one.

Do not add dummy locals, padding declarations, arbitrary `volatile`, opaque constants, invented helper variants, fake helpers, binary patches, or unrelated flag changes to force the score. Targeted compiler directives require a demonstrated call-boundary mismatch and a documented reason; see [inlining](../../compilers/msvc-common/patterns-inlining.md#targeted-pragmas).

Evidenced source levers (project policy; seen on VC5 (Dune 2000)):

- Include reordering is allowed when a measured matching gain shows the original declaration order. This overrides a sorted-include convention.
- Use `volatile` only as a last resort for byte-evidenced stores or reloads with no natural source shape. Give the evidence in a comment
  with the game's reconstruction marker. Score-only `volatile` stays forbidden.
- Inline `__asm` is not generally allowed. Show each case with its evidence to the maintainers and wait for a decision.

For a stubborn residual, try in this order: ordinary source shapes and the [shared patterns](../../compilers/msvc-common/README.md); the compiler's own guide
([ID numbering](../../compilers/vc5/id-numbering.md) for VC5, [diagnosis](../vc6-diagnosis/SKILL.md) for VC6); then the levers above.

## Verify behavior separately

Check each return path, receiver, actual member/index, evaluation order, side effect, integer conversion, floating point rounding boundary, and ownership/destruction sequence. Resolve logical variable identities before dismissing a register or stack-slot permutation.

Inspect relocations and data independently, especially BSS addends. Compare the paired symbol count and expected functions. An entry disappearing from the differing list may have become unpaired.

Where a contained routine can run independently, a differential harness can compare original and reconstructed outputs. Exercise meaningful boundaries and observable writes; preserve return values, buffer sentinels, input consumption, and state changes. Original objects need compatible dependencies and ABI before they can be linked into a harness.

## Data and initializer pass

Follow [module data](../module-data/SKILL.md) before claiming module completion. Compare data/BSS inventories, pointer bindings, storage/order and generated initializer/registration records. List unknown ownership and missing initializers separately from function scores.

## Finish and record

Report behavioral verification and matching status separately. Retain stable residuals with the exact compiler profile, source/reference identities, instruction evidence, tested source forms, and remaining uncertainty.

A compact record is sufficient:

```text
Target: image hash / RVA / linkage name / module
Build: compiler components / flags / headers / configuration
Baseline -> result: score; code size; instruction count; frame size
Tried: source hypothesis
Observed: instruction/frame/relocation effect
Behavior: checked paths and any correction
Coverage: paired symbols; affected callers rechecked
Residual: exact difference, uncertainty, next useful test
```

Run a wider build when declarations, shared headers, or dependencies changed and the build is configured. Do not claim a link or runtime check from an object comparison. Commit verified steps under [the checkpoint policy](../../core.md#commits). Launch the game only when the task asks for it.
