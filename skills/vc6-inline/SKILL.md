---
name: vc6-inline
description: Trace why a native VC6 build expands or retains a particular helper call, including nested calls and budget differences across games.
---

# Diagnose a VC6 call boundary

Use this when an expected call is missing, a helper survives unexpectedly, or a stack difference accompanies a changed call.
The trace covers the current source compiled by VC6 on 64-bit Windows. Only the original image can establish the retail effects.

## Establish the site

Follow [comparison](../comparison/SKILL.md) and [export repair](../export-repair/SKILL.md). Check the target, receiver, arguments,
return use and the surrounding branches. Check indirect calls, tail calls and folded identities before inferring expansion.
A missing call can be dead code, a different expression or a missing operation. Match repeated sites by block and arguments.

## Observe the compiler

Run `ws doctor` and `ws toolchain check GAME`. Choose a worker name no other run is using. This example uses PowerShell.

~~~powershell
.\ws.cmd unit ra2 code/fly --worker turn --compare
.\ws.cmd inline ra2 code/fly Nearing_Target --worker turn
~~~

Both commands accept `--source PATH` to a private code directory. Use the same path for both. The comparison uses the workspace project.
Check that its module and bindings describe the private checkout. Use a unique substring for the outer function or its exact decorated
name in single quotes. If the helper has no out-of-line body, trace the caller that contains the expansion.

The tracer uses hardware breakpoints in its checked compiler child. It checks two observations against ordinary builds.
Use `local/workers/GAME/NAME/inline/trace.json` after a successful run. Reusing the worker replaces the trace.
The names are compiler linkage names. Indices start at zero. Follow `parent` and the per-parent `occurrence` to distinguish repeated checks.
The second observation records terminal budgets and the final running size. A missing event invalidates the run.
Use `ws capture GAME MODULE --worker NAME` to verify unchanged IL replay before varying compiler state.

~~~powershell
$t = Get-Content -Raw local/workers/ra2/turn/inline/trace.json | ConvertFrom-Json
$t.sites | Where-Object { $_.name -like '*DirType*' } | Format-Table name,depth,cost,budget,remaining,decision
~~~

## Explain the decision

- A row means the candidate reached the depth check. A missing row does not establish a budget refusal. Check definition visibility,
  front-end eligibility, specialization, recursion and the enclosing expansion first.
- `expanded` means the compiler fetched the body and reached the completion point. Check the final code for subsequent optimization.
  A fetch alone is inconclusive. The rejection labels infer the earliest failed gate from observed inputs.
- `budget` is local to this expansion. For an ordinary eligible callee the cost must exceed both 40 and the remaining budget to fail
  that test. Even a free call can have costly children. Check the preceding siblings and enclosing site counts in compiler order.
- Example from a release-profile trace: 2,217 units less a direct charge of 53, divided among 20 sites, gives a child budget of 108.
  A subtraction spends 50, leaving 58. A 30-unit wrapper spends zero. Its sole child gets 58, so costs 58 and 59 predict opposite outcomes.
  See [VC6 inline expansion](../../compilers/vc6/rules.md#inline-expansion) for the controls and limits.

Add `--cost-window HELPER --maximum 600` to vary one callee estimate at every observed occurrence. The model first reproduces the actual
terminal totals. In `sensitivity.windows` each range gives the changed indices, skipped sites and the first newly accepted site in `stop`.
An unseen subtree ends the prediction. The order, eligibility, root estimate and depth limits stay fixed. A missing candidate has no budget result.
Compare against [emitted transfers](../vc6-diagnosis/SKILL.md) and check the whole caller before proposing a test.

## Test an occurrence

Use the [front-end procedure](../vc6-research/SKILL.md#locate-the-front-end-evidence) with `--sites`. Check the candidate's owner,
source, and ordinal. A null placement can mean competing expressions or a missing ancestor. `local` counts sibling matches.
Only `aligned` includes the parent chain. For a full inventory use `--unit-sites` in a different worker. Check every root,
including empty lists and unsupported expressions. A zero enumeration with entry and completion proves no measured candidates.
An absent trace proves nothing. Neither observation establishes why a helper failed eligibility.

Before calling `infer`, require `association.aligned == association.total` on every single-caller receipt.
If any path is unresolved, report the supported gates and transfers separately and stop before the matrix.

Build a local JSON matrix from the single-caller receipt. Record the path from the outermost candidate to the target, with exact
native names and one-based occurrence under each parent. Include the same helper's other callers and all decisions to protect.
See [Inline decision experiments (`toolkit/vc6/diagnostics.md`)](https://github.com/OpenTS-Developers/Decomp_Toolkit/blob/main/vc6/diagnostics.md#inline-decision-experiments).
Start with a matrix like this, substituting measured values.
For nested sites, include every pair on the path. Generate digest with `(Get-FileHash PATH).Hash.ToLowerInvariant()`.

~~~json
{
  "schema": "vc6-infer.v1",
  "cases": [{
    "game": "ra2", "worker": "costs", "digest": "SHA256_OF_TUPLES_JSON", "root": "CALLER",
    "targets": [{"index": 0, "path": [["HELPER", 1]], "expect": "retain"}]
  }],
  "axes": [{"kind": "cost", "name": "HELPER", "values": [58, 59]}]
}
~~~

~~~powershell
.\ws.cmd infer local/scratch/inline-matrix.json --worker fit
~~~

Read `local/workers/FIRST_GAME/fit/infer/inference.json`. Inspect the conflicts and the earliest unknown on each interval.
Start with one axis. Test a second only to distinguish competing fits. An extra sibling can halve a child's budget even when
the callee's cost stays fixed. A newly accepted subtree has unknown effects. A prior contradiction still excludes that case.
If two repeated calls trade decisions and the retained count stays fixed, reject the wrong occurrence.
Use optional diagnosis receipts for separate target and rebuilt transfers. A repeated name or aliased address needs independent
block, argument and signed relocation checks. No fit within one grid excludes only those hypotheses under the stated assumptions.

## Predict a reviewed edit

Use the experimental procedure in `toolkit/vc6/measured.md`. Start with a sealed ordinary packet and a separately
authenticated B export. Check the exact source, compiler, normalized controls, raw repeats, producer and all ordered
associations first. Stop on a missing link. Use the supplied packet hash and a fresh worker.

~~~powershell
.\ws.cmd measured predict ra2 $B --digest $BHash --worker answerb
.\ws.cmd infer $Matrix --predict --worker answergrid
~~~

Save status, stdout and hashes of `offline/prediction.json` and `infer/inference.json` under their workers.
The second command is optional. Its vc6-predict.v1 grid omits expect and tests supplied assumptions. Keep the first
machine answer and your own forecast separate. Cite root, parent chain and occurrence. Check every scenario,
margin, first change and stop. A new accepted subtree can leave the suffix and finish unknown. A skipped descendant
never ran. A mixed range needs a measurement. A verified empty list has no inline decision.

Freeze the B answers before C1-only refinement. Check stream and source identity, gate assumptions and range misses.
Seal all answers before compiling the edit. Verify transfers, frame, callers and storage independently on ordinary
artifacts through the [matching gate](../matching-gate/SKILL.md). Never infer a historical cause from a grid.

## Separate a forced observation

When natural edits also change other definitions, test whether retaining one expansion is sufficient for a downstream effect.
Freeze the ordinary evidence and expected effect first. Use a fresh replay worker with the same arguments. From the original successful tuples.json, extract
`retention_requests[i]` for the verified zero-based visit. Stop if null. Preserve all fields and types. For example, with the
receipt in `$r` and the selected index in `$i`, use the following in PowerShell on a fresh output path.

~~~powershell
if ($null -eq $r.retention_requests[$i]) { throw 'Unsupported site' }
$r.retention_requests[$i] | ConvertTo-Json -Depth 64 | Out-File local/scratch/retain.json -Encoding utf8 -NoClobber
.\ws.cmd tuples ra2 code/fly Nearing_Target --sites --retain local/scratch/retain.json --worker retain
~~~

Require the measured identity, matching inert observations, identical pre-decision path, one intervention per changed replay,
a terminal refusal and repeatable whole-unit effects. Check the original caller, data, frame, new definitions and all transfers.
The forced depth refusal says nothing about the historical cause or whether any source change can produce it.
Reject unknown eligibility or a stale receipt. Never use a forced object in a comparison gate. Test the hypothesis on ordinary
private source pairs with the [research procedure](../vc6-research/SKILL.md), then return to the ordinary workflow.

Write down one source hypothesis, predicted call, frame change and affected controls before compiling it. Test all corresponding games.
If one caller must expand at a lower budget than another caller that must retain the same specialization, cost alone cannot explain both.
Check helper nesting and expression shape at the callers. Avoid steering the compiler to meet a numeric threshold.

Use ordinary [worker comparisons and the combined gate](../matching-gate/SKILL.md) to verify changes. Record the trace inputs,
the parent chain and both gains and losses. An exact callee can have different costs in different source forms.
