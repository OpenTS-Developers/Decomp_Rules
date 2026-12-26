---
name: vc6-research
description: Investigate an unexplained VC6 compiler decision with a minimized probe, verified toolchain, independently checked controls and a falsifiable prediction.
---

# Run a VC6 compiler experiment

Use this after [site diagnosis](../vc6-diagnosis/SKILL.md) or when a measured compiler rule fails. Follow
[build profile](../build-profile/SKILL.md) and the [VC6 pack](../../compilers/vc6/rules.md) for the applicable profile.

## Freeze the question

Record the current observation, at least one alternative, the earliest decision separating them and a prediction before running the variant.
Name the observations that would refute it. Include a positive and an insensitive control. Reserve unseen families together with their callers
before tuning a model. Historical outcomes are regression checks. Keep probes, original paths, external research notes and reports local.
Never copy compiler binaries into the toolkit.

## Establish controls

Run `ws doctor` and `ws toolchain check GAME`. Use a private worker per active case, with consistent source spelling, PDB starting state,
compiler directory length, temporary prefix length and option order. Run legacy tools through the workspace launcher only.

~~~powershell
.\ws.cmd capture ra2 code/fly --probe --worker tiny
.\ws.cmd capture ra2 code/fly --worker sample
.\ws.cmd capture ra2 code/fly --worker sample --verify-only
~~~

The probe's changed-source challenge tests whether the driver consumes captured streams. For the real unit require the NMAKE control,
ordinary repeats, two independent captures and matching unchanged feeds. After success, read `probe/verified.json` for `--probe`
or `capture/verified.json` for a real unit in the worker directory.
Reverification checks saved artifacts against current inputs. It does not perform new compiles. The feed object's type server belongs
to the capture PDB. A fresh feed PDB has a separate identity. Do not infer valid header lines from normalized object equality.

## Locate the front-end evidence

When two spellings have the same object code but different callers, compare their front-end records before testing allocator changes.
Use the same profile and separate, fresh workers. For a standalone probe, add `--probe PATH` to compile that file with the module flags.
The private copy is probe.cpp. Use absolute includes for companion headers. Count the initial preprocessing of the profile unit.
The driver checks the specific expected missing-seed C1083 and exit 2 on both captures. A different failure invalidates the run.

~~~powershell
.\ws.cmd tuples ra2 code/fly Nearing_Target --sites --worker costs
$r = Get-Content -Raw local/workers/ra2/costs/tuples/tuples.json | ConvertFrom-Json
$b = $r.bodies | Where-Object { $_.PSObject.Properties.Name -contains 'tuples' }
$b | Select-Object handle, start, end, count, info, costs
$r.association | Select-Object total, local, aligned, located, missing_records
$r.inline.sites | Format-Table name, parent, occurrence, budget, cost, decision
~~~

Require command success and a complete tuples.json. An attempt file alone is insufficient. Verify pins, arguments, dependency hashes,
controls and both feeds. Read each EX span against its GL record and the independent compiler observation. A missing record supports
structural decoding only. The cost excludes information tuples. It saturates at 65535 before signed 16-bit interpretation.

For an expression, inspect its tuple byte range, file ID, line and operands. Confirm a unique path and occurrence in
`association.placements` with the [inline procedure](../vc6-inline/SKILL.md). Swap equal-cost expressions or change one occurrence
to test a location hypothesis. A header can own the operation. Macro expansion and generated work can share a logical line.
Keep unassigned work in the total. If the file, bounds or path are uncertain, stop at cost evidence.
A swapped expression can leave both the emitted bytes and total count unchanged.

## Measure one proposed source edit

For a prospective inline question use the experimental [inline procedure](../vc6-inline/SKILL.md#predict-a-reviewed-edit)
and the worked example in `toolkit/vc6/measured.md`. Keep the unaided answer with the ordinary packet. Acquire repeated
single-root measurements, then record the unmodified offline prediction before your interpretation. Pin exact source
and evidence hashes before and after the edit, all consumer units, stable neighbors, competing explanations and the
first falsifier. A supplied cost range is conditional. Refuse unresolved receiver, macro, conversion or argument effects.

Separate capture from edited verification. Require two matching C1 captures with a guarded failed seed read, exact
diagnostic and no optimizer evidence before releasing the allowlisted refinement. A back end can launch without
reading the program. Preserve the first answer if refinement fails. Never use a combined variant runner before sealing.
Check launch limits, elapsed time, disk and sampled process memory including failed attempts. Retain every outcome
and return to the [ordinary gate](../matching-gate/SKILL.md) with repeated objects.

## Test a reviewed source batch

Use this when an expression or shared header can change multiple callers. Start with one change and one falsifier.
Read [Reviewed source alternatives (`toolkit/vc6/diagnostics.md`)](https://github.com/OpenTS-Developers/Decomp_Toolkit/blob/main/vc6/diagnostics.md#reviewed-source-alternatives).
Freeze the full private source inventory, module flags,
native names and protected consumers. Review each replacement for lifetime, aliasing, side effects, conversions and signedness.
Use the same conceptual edit in every corresponding game or document the missing path as an exclusion. Do not mix independent trials.

~~~powershell
.\ws.cmd hypotheses local/scratch/choices.json --worker alternatives --stop-after 1
.\ws.cmd hypotheses local/scratch/choices.json --worker alternatives --resume
~~~

Count preprocessing and failures. A closed two-unit fixture normally takes ten passes per trial including verification.
At a deliberate pause, check attempt.json for paused status and case000/result.json for baseline evidence.
On resume require unchanged inputs and receipts. After completion check batch.json in the first game's worker under hypotheses and all
case result.json files. Compare each unit's before and after input hashes. Use the union, including headers seen on only one side.
Inspect the ordinary and repeat outputs, each protected signature, unknown entries, storage digest and all exact losses.
Binding fields are ordered by offset, symbol name, relocation kind, signed addend and binding attributes.
If instruction bytes agree and a call now binds another symbol, report the changed field, target and signed addend. A protected
binding change rules out adoption even if the primary row improved. Output groups retain all spellings with that result.
A failed compile or absent consumer leaves the outcome incomplete. Any game sample is inconclusive about remaining callers.
Do not promote a sample or apply any output automatically. Return to the ordinary [matching gate](../matching-gate/SKILL.md).

## Minimize and discriminate

Keep calling convention, flags, visible definitions, use sites and observable side effects. Reduce one axis at a time until both the effect
and the insensitive control survive. Recheck the whole unit, including data, relocations and failed cases. Set elapsed time, memory scope,
disk and sample bounds before a sweep. Preserve logs on errors. Never feed unverified transformed records to the compiler.

- For [inlining](../vc6-inline/SKILL.md), separate candidate eligibility, gate outcome, body expansion and emitted effects. A plain 13-update
  leaf stayed outlined without reaching the measured depth check. An explicit 76-update leaf reached that check and exceeded budget.
- For [state](../vc6-state/SKILL.md), use a natural pair first. Separate ordinary builds, unchanged replay, newly generated IL and any forced trial.
  Never combine the best bodies from different runs into a unit claim.
- For [frames and branches](../vc6-flow/SKILL.md), distinguish observed machine effects from inferred source and allocator causes.

Keep the command, hashes, input provenance, prediction, actual result, all changed neighbors, costs and next falsifier. Report abstentions,
unresolved cases, invalid trials and wrong predictions against the initial sample. Validate a reusable rule on an independent case and
include a portable counterexample test. Publish only bounded compiler findings in the compiler pack. Keep game evidence local to its project.
