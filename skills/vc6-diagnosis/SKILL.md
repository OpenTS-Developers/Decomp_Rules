---
name: vc6-diagnosis
description: Investigate an unexplained native VC6 diffzilla row, check a sibling or plan an isolated compiler experiment before changing game source.
---

# Diagnose one VC6 difference

Use [comparison](../comparison/SKILL.md) for ordinary measurements. Here the question is what evidence would distinguish two causes.
Start with one counted definition and an exact neighbor in its unit. Record what you expect to see, including a result that would change your mind.

## Collect a fresh comparison

Run `ws doctor` and `ws toolchain check GAME` for the relevant games. Check that the reference manifest matches the selector and installed diffzilla.
Run `ws ref GAME` if the reference is missing or stale. Use a fresh worker. For example, in PowerShell,

~~~powershell
.\ws.cmd diagnose ra2 code/fly Nearing_Target --worker turn --sibling tibsun --sibling yr
.\ws.cmd diagnose ra2 code/fly Movement_AI --worker guard
$r = Get-Content -Raw local/workers/ra2/turn/diagnose/evidence.json | ConvertFrom-Json
$r.issues
$r.coverage
$r.site.first_change
$r.site.transfers | Where-Object { $_.target.offset -eq 0x25d } | ConvertTo-Json -Depth 9
~~~

Use a unique substring or a single-quoted full native name. Siblings use full linkage in the same module and their own workspace checkouts.
An exact sibling is a candidate. Verify receiver, arguments, helper specialization, build flags and corresponding path before using it as a control.
For a private checkout use `--source DIR` with its code directory and matching sibling project directory. Keep an independent worker for each
case you need to inspect again. Reruns replace raw files. The history in that worker retains observations and identities.

## Read the evidence in order

1. Check for a successful command and fresh evidence. Check image, project, source and current object hashes before joining older records.
   Read the two raw exit codes, stderr, unit diagnostics, missing definitions and function coverage. Exit 3 can accompany a complete site.
   An incomplete unit cannot prove that all neighbors survived. A missing body takes a separate path from a changed instruction.
2. Resolve uncertain ownership, extents, aliases, unbound references and surprising addends with [export repair](../export-repair/SKILL.md).
   Limit any observation to verified spans. Report bytes-match and extent-unconfirmed as such. Inspect the complete scores.json for losses.
3. Locate the first raw byte relative to each body and the first changed aligned operation separately. A relocation placeholder can differ
   even in an exact row. Check field kind, linkage, signed addend and observed destination. Compare branch destinations before interpreting widths.
   The paired rows use diffzilla alignment. A matched destination row is a clue. Verify the surrounding blocks and branch polarity.
4. For each changed transfer, inspect receiver and argument setup and the use of the return value on both paths. Keep repeated occurrences
   in order within their blocks. Check shared tails, dispatch and elimination. An indirect operand alone cannot identify its runtime target.
   Use [VC6 inlining](../vc6-inline/SKILL.md) for a helper hypothesis and compare the ordinary object digest, inputs and flags first.
   Treat source lines as hints from the rebuild. A missing type server or header location limits source attribution.
5. Predict the effect on the target and protected callers before the next experiment. A changed frame can reflect an earlier call change.
   Check call survival and frame size independently. A real immediate, memory operand or target mismatch deserves investigation even near an exact row.

For a persistent frame or order difference, use [flow analysis](../vc6-flow/SKILL.md). For an unchanged source body, test the numbering
([compiler context](../vc6-state/SKILL.md#is-a-mismatch-only-numbering)). Follow [compiler research](../vc6-research/SKILL.md) if a measured model fails.

## Check a helper or a disputed definition

Use this when handwritten arithmetic recurs, a helper seems missing or an inline definition has several plausible owners.
An independent reviewer should write down candidate ownership, argument types and a falsifier from the evidence before seeing
earlier attempts. Check sibling idioms, real receivers, conversions, default arguments and special members where relevant.

~~~powershell
.\ws.cmd helpers ra2 code/fly Is_Complete_Turn --file face.h --file fly.cpp --worker sourceindex
.\ws.cmd helpers ra2 code/fly helper --probe local/scratch/helper.cpp --worker example
.\ws.cmd tuples ra2 code/fly caller --probe local/scratch/helper.cpp --sites --worker visits
~~~

For experimental RA2 nested expressions and repeated runs see [helper discovery](../helper-discovery/SKILL.md).

Replace helper and caller with their source names. In helpers/index.json distinguish missing or failed files from an
unresolved span or a declaration with a limitation. An unsupported definition may still have indexed calls.
Require no missing selected files or relevant failed spans before comparing candidates. Compare parameters, types, literal values,
operand order and effects. The parser supports only a narrow subset of simple free-function returns. A changed sign or constant can
invalidate a proposed helper. A template, implicit copy, default expression or side effect may be outside the parser.
A macro and a manually expanded expression can give identical output. Verify possible call spellings against measured expansions.
Use the [inline procedure](../vc6-inline/SKILL.md) with the actual caller, and the same --probe if appropriate, to confirm a visit.

Compare visible declarations, surviving definitions and caller effects before proposing class, header or source-file placement.
Require matching specialization, type, receiver, argument and path evidence per game. Record splits, differences and missing cases.
If placement is ambiguous, keep the alternatives. Treat any additional caller with contradictory effects as disproof of the joint
hypothesis. Never infer a new helper from a score or paste preprocessed coordinates into source edits.
Use [ordinary reviewed alternatives](../vc6-research/SKILL.md#test-a-reviewed-source-batch) before returning to the matching gate.

## Separate operand risks from compiler choices

Read routing in the diagnosis receipt for the evidence, confidence, suggested command and falsifier. Replace FRESH with
a new worker. Only follow the route after checking coverage and source identity. A call candidate can also reflect elimination
or alignment. A partial unit cannot clear other callers. Inspect site.immediates across the selected rows, including unknowns
and exclusions. Group by operation, register and effective value pair. Check each use independently before suggesting a shared cause.

For synthetic bytes only, use [Synthetic witnesses (`toolkit/vc6/diagnostics.md`)](https://github.com/OpenTS-Developers/Decomp_Toolkit/blob/main/vc6/diagnostics.md#synthetic-witnesses)
and a reviewed domain.

~~~powershell
.\ws.cmd behavior ra2 local/scratch/witness.json --worker witness
~~~

For a read-only check, the same guide shows immediate(left, right) and evaluate(left, right, cases, live).
Require complete relocation knowledge. Missing coverage stops interpretation. An imm8 of ff and imm32 of ffffffff
can both mean minus one. A changed constant can be overwritten before use. Verify the input, live outputs and path in
behavior/comparison.json. Reproduce a difference independently. Agreement covers only the listed states and observations.
Stop on unknown calls, paths, aliasing, faults outside the contract or floating point. Never extrapolate this check to a game.
Preserve intentional defects. Return to the ordinary [matching gate](../matching-gate/SKILL.md) with unresolved risks recorded.

## Check a prospective inline decision

For a reviewed single edit, start with the [measured procedure](../vc6-inline/SKILL.md#predict-a-reviewed-edit).
Require a stable ordinary control and a complete ordered baseline for each measured root. Missing evidence, a verified
empty list and a refused expansion are different results. Record the first unsupported fact. Preserve the tool's
original output separately from your predicted instruction and alternatives. A new expansion may invalidate a later
budget even when the first boundary remains stable.

After sealing, test your falsifier on the ordinary pair. Compare each occurrence and its arguments, tail jumps,
aliases, signed addends, frame and stable neighbors. Preserve unknown caller effects, check the full input closure
and report code, storage, position and debug differences separately. Return to the [matching gate](../matching-gate/SKILL.md).

## Record the experiment

Use `--against NAME` to compare selected fields across all rows with a separate saved diagnosis worker for the same unit and game. Inspect `unit_delta` and
the issues from both workers. It accounts for added and removed rows, including data. Equal scores cannot establish equal object bytes.
The baseline is a saved experiment. Use its recorded inputs when explaining a difference. Siblings require their own comparisons.

Pass `--trial FILE` for a JSON prediction. Fill in the nonempty strings `hypothesis`, `evidence`, `prediction`, `disproof`, `protected`,
`alternatives` and `next_test`. Keep the initial prediction with the observed result. Record failed trials and reasons separately when a run
ends before publication. Keep the ordinary observation separate from replay, forced trials and behavior verification. Report the first supported
cause, the exact offsets, uncertainty, control outcomes and the next discriminating test. If evidence is insufficient, say what is missing.

In a report's results table add a **Found by** column: the `ws` command (or `reading`) whose output pointed to the change, and `none` for a
trial that was kept without one. Name one tool per row, not every tool that ran. Add one line for a tool that misled or stopped.

Diagnostic reports never update accepted results. Follow the [matching gate](../matching-gate/SKILL.md) for any separate integration work.
