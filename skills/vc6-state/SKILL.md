---
name: vc6-state
description: Test whether unchanged VC6 code varies with earlier optimized functions or declaration order, using isolated source probes and whole-unit controls.
---

# Test VC6 compiler context

Start from [site evidence](../vc6-diagnosis/SKILL.md) when the same body changes across builds. Check included definitions, macros, types,
compiler switches and preprocessed tokens first. A shared spelling can still lower to different operations.

## Is a mismatch only numbering?

Start here when a header change moved a function whose body did not change. Insert at the suspected declaration.
Use `ws shift`. Replace `GOOD` and `BAD` with the revisions to compare.

~~~powershell
.\ws.cmd shift ra2 code/house AI_Plan_Defense@HouseClass --commit GOOD --reference-commit BAD --file abstract.h --before "Coord Center_Coord(" --worker plan
~~~

- **drift shown**: unused typedefs alone give the same instructions and relocations as BAD. Accept and list the loss. Never add filler.
- **sensitive to numbering**: exact at one count, not at another. Drift is possible.
- **not shown**: no evidence against drift. Try other counts or lines, and keep looking for a source cause.
- **excluded at this insertion point**: only from `--sweep` (65 or more builds). It holds for typedefs on that line only.

The first verdict needs a reference. Options: `ws shift` in `toolkit/vc6/diagnostics.md`.

## State the prediction

Identify a pair of ordinary builds and the first changed instruction. Predict a specific effect and name stable neighbors. A useful test
separates the position of a function from its handle, and code variation from moving data. Reserve a worker per investigation.
Use `ws doctor` and `ws toolchain check GAME`. Run unchanged replay on the selected profile before experiments.

~~~powershell
.\ws.cmd capture ra2 code/fly --probe --worker control
.\ws.cmd variants ra2 code/fly --worker context --axis phase
.\ws.cmd variants ra2 code/fly --worker context --axis declarations
~~~

The module supplies flags. Only a **standalone probe** is compiled. The bundled fixture measures a conditional inline expression
in the first and second optimized functions. To use `--probe PATH`, supply a small self-contained C++ source with unique functions and
ordinary auxiliary extents. It is copied under a fixed worker name. Avoid includes relative to the original file and check the recorded dependencies.

## Read the result

Check `local/workers/GAME/NAME/variants-AXIS/variants.json`. Require `complete`, the closing baseline repeat and the expected optimizer events.
Check the baseline, traced build, unchanged feed and final ordinary build in each case. Each prefix creates new source and new IL.
No synthetic state was injected into an unmodified capture. Use case numbers to reconstruct the simultaneous results.

- **Phase** compares no predecessor, an optimized predecessor and one with global optimization disabled. In the bundled RA2 example the
  first function changes from 27 to 28 bytes when it enters at phase one. With the same handle and a disabled predecessor it returns to 27.
  Its three original neighbors keep their code. Compare the observed optimizer sequence, including added functions, before attributing a change.
- **Declarations** begins with four offsets. Inspect timing, output volume and memory before any wider trial. Use a fresh worker and at most
  `--samples 64` at one insertion point. Set `--seconds`, `--disk-mib` and `--memory-mib` explicitly when changing the budget.
  These soft limits are checked after each case. Memory measures the Python driver. Compiler child memory is outside this measurement.
  The observed handles belong to functions entering the global optimizer. Their offsets do not establish the values of data-symbol handles.
- Read `stream_prediction` separately. It fits disjoint 16-bit increments from offsets zero and one and checks the remaining natural captures.
  It compares complete IN, SY, GL and EX streams plus DB outside the independently checked capture signature. A match validates these byte
  predictions only. It does not identify every field as a symbol or justify editing any stream. No predicted bytes are passed to CL.
- Compare `code_groups` for instruction and relocation differences and `groups` for the conservative version that includes all non-code sections.
  An unrelated data change can split the latter. Inspect the ordinary objects at recorded file offsets, including relocation targets and signed addends.
  Use the normalized unit digest for simultaneous equality. Never assemble an outcome from different prefixes.

Report unchanged in tested states, varies, or inconclusive. Include sample count, failed controls, elapsed time, memory scope and storage.
No variation in a bounded sweep proves little about a different unit. A positive result needs a natural source witness before attributing
a game mismatch. Never add filler declarations, optimizer switches or artificial predecessors to accepted source.

## Trace a context in order

When a helper is processed before a caller in one build, use `ws tuples GAME MODULE --unit-sites --timeline --worker NAME`.
Check both complete timelines and every common root and gate. A set of the same events in a different order fails the join.
Separate prior callee optimization from the phase flag and from eligibility. A changed flag alone may leave every operand unchanged.
For a bounded standalone forecast use `ws forecast GAME MODULE --probe PATH --training PHASE_WORKER --worker NAME`
after a phase sweep. Require prediction.json to precede the edited back end and its digest to match assessment.json.
A changed literal can leave a phase signature intact. The touched body and its potential callers remain unsupported.
Do not predict arbitrary unit output from a standalone match.

## Test a register choice

Use this for unexplained register or ordering drift after checking types, calls, frame and true operand differences.
Use a small self-contained C++ source.

~~~powershell
.\ws.cmd registers ra2 code/fly --probe toolkit/vc6/handles.cpp --worker colors
$r = Get-Content -Raw local/workers/ra2/colors/registers/registers.json | ConvertFrom-Json
$r.functions | Select-Object name, handle, first_mismatch
$r.functions[0].choices | Format-Table index, group, occurrence, predicted, observed, agrees
~~~

Check the ordinary controls and both traces per axis. The ordered coloring records in color0/allocation.json under registers
include mask, signed costs, priority, preferences and runtime order. For an eligible register i the mask contains bit i.
Pick the lowest cost, breaking ties in observed order. Indices 1 through 8 mean EAX, ECX, EDX, EBX, ESP, EBP, ESI and EDI.
Stop at the first discrepancy. For a scratch request check its own cursor, occupied registers, conflicts and store.
Index costs by register number. Start at the cursor and wrap once. An exclusion event shows the mask before removal.
Use the mask at the decision itself to predict that choice. Verify each axis's two raw ordered event streams and both hashes
in receipts. Object and PDB digests are in the individual allocation.json files. A separate attempt file can still say started.
An empty volatile set does not establish a spill. A bypass store does not test the rotation rule.

Add `--ranges` for repeated group creation and reuse. Check generation and rewrite order before equating numeric keys.
Equal choices can accompany [swapped loads](../vc6-flow/SKILL.md#swapped-stack-reloads). Group IDs are not names. Return to instruction, binding
and [flow checks](../vc6-flow/SKILL.md) and a controlled pair. A diagnostic intervention is never a candidate.

## Test an ID shift during replay

Use `ws handles` to find which IDs matter, on a probe or a unit without class RTTI. On other units one declaration also reorders
generated symbols. The tool then refuses, names the first such event and points to `ws shift`, as `ws sensitivity` does.
It changes decoder results only during private replay and checks the shifts against ordinary source changes first.
See the [decoder evidence](../../compilers/vc6/diagnostics.md#handle-translation) for the controls and a positive example.

~~~powershell
.\ws.cmd handles ra2 code/fly --probe toolkit/vc6/handles.cpp --worker ids --allocator --samples 4
.\ws.cmd handles ra2 code/fly --probe toolkit/vc6/handles.cpp --worker split --at 10 --offset 33
.\ws.cmd handles ra2 code/fly --probe toolkit/vc6/handles.cpp --worker data --select addresses
.\ws.cmd handles ra2 code/fly --probe toolkit/vc6/handles.cpp --worker other --select complement
~~~

For a real unit omit `--probe`. The empty-include baseline is itself a new context: check it against the unit of interest first.
Reuse an ID only within the exact input that produced it.

1. Record the expected changed bodies, stable neighbors and an alternative cause. Run the default offset, then a different value or
   a different insertion line in a probe. In `handles/handles.json` require `complete` and `ordinary_verified` for the tested offset.
2. Check `calibration.coverage` and the observed ID range. Decoder sites can read fixed numbers, handles, or both. A nonuniform change
   or reordered event is a reason to stop. Changing more than the numbering invalidates the simple shift hypothesis.
3. For `--allocator`, compare the address handles, bucket numbers, released keys, reused keys and actual traversal in each function.
   An unchanged sequence of numeric keys can visit different values after record reuse. Treat a different register choice as an observation.
4. Isolate a subset with `--select addresses`, its complement, or repeated `--only ID`. Use `--remap OLD=NEW` for explicit
   injective maps only within the measured ID set or into fresh space. Check the capacity-only control and forced repeat.
   A selective intervention cannot identify an original declaration or prove the context is naturally reachable.
5. The optional standalone `--samples N` sweep verifies each offset against its own ordinary build. Check the four-offset cost first.
   Follow the same whole-unit rule as the ordinary probes and include inconclusive cases. Keep all diagnostic objects private.
