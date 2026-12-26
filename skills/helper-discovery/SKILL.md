---
name: helper-discovery
description: Investigate possible pasted helper bodies or repeated source fragments in RA2 VC6 and Dune game VC5. Use for experimental source triage only. For binary alignment or acceptance use comparison.
---

# Investigate a repeated computation

Start with the actual game profile, compiler rules and [analysis](../../core/analysis.md). Keep a manual search as a control.
Write down the owner, candidate behavior and a difference that would rule it out. Search the source and verify active code against
the native stream. VC6 also has `ws helpers` for inexpensive token searches. Keep Dune's own naming rules and VC5 settings.

## Check the adapter

Run from the workspace root in PowerShell. These portable controls require no LLVM or game. The first accepts a nested receiver,
the second rejects reordered guards and repeated effects, and the third separates a call from a pasted expression.

```powershell
python -B -m unittest discover -s toolkit/tests -p test_helper_search.py -v
python -B -m unittest discover -s toolkit/tests -p test_fragments.py -v
```

Look for test_nested_receiver, test_loose_false_friends and test_overload_and_call. A passing test says nothing about a particular game.
Use short fresh worker names. Dune needs room for hs plus the worker under the 48-character TEMP limit.
A virtual #line path may stop acquisition. Never invent a dependency file to fill it. For a missing parser control run

```powershell
.\ws.cmd fragments ra2 --module code/fly --helper Is_Ion_Sensitive --worker noanalysis
```

Require nonzero status and a request for both parser inputs. Stop that attempt. Never count a failure as zero hits.
A used worker, rejected hash or unsupported option is also a stop. Save stderr, argv and exit status, even on failure.

## Run one bounded search

Run `.\ws.cmd doctor` first. Use a trusted installed Windows x64 libclang 21.1.4 and a private unpacked clang 21.1.7
Python binding root containing clang/cindex.py. Both files are hash checked. If unavailable, stay with manual search.
Do not install DLLs or change the native environment. Set `$LibclangPath` to the verified DLL's absolute path and adjust the binding directory below.

```powershell
$parser = @('--library', $LibclangPath, '--binding', 'local/scratch/clang/binding')
.\ws.cmd fragments dune2000 --module code/uiobject --helper RefreshNetworkUI --worker scanui @parser
.\ws.cmd fragments ra2 --module code/map --clusters --worker scanmap @parser
```

Select one or two distinct primary code modules with repeated `--module`. Use a short helper name and disambiguate overloads
with `--at code/uiobject.cpp:LINE`. Replace `LINE` with the current first line of the function definition.
For discovery supply no helper. Use `--index` to prepare only.
Save the printed index digest independently at acquisition. Reuse an unchanged trusted worker with that digest only.

```powershell
.\ws.cmd fragments dune2000 --from-worker scanui --digest $savedDigest --clusters --worker groupsui
```

Rebuild cold if the environment, include search or directory structure may have changed. The reuse check covers recorded files,
stream, producer, parser, profile and direct directory listings. It cannot prove the absence of all new shadow headers.

## Inspect the first output before refining

Save the first results.json under local/workers/GAME/WORKER/fragments and its SHA256. Read the corresponding index.json
and numbered source.i streams in the producer. Record omissions and status before any manual filtering. For example

```powershell
$file = 'local/workers/dune2000/scanui/fragments/results.json'
Get-FileHash $file
$r = Get-Content -Raw $file | ConvertFrom-Json
$r.coverage
$r.subject
$r.results | Select-Object -First 5 | ConvertTo-Json -Depth 60
```

- Check rejected definitions, diagnostics, unknown regions, unconfirmed lines, skipped counts and warnings. Only top-level
  definitions in the selected .cpp files are eligible. Headers, templates, nested definitions and legacy loop scope can be missed.
  Fatal diagnostics, more than 80,000 nodes per unit or more than 400 leads in a search can stop an attempt.
- Read one ranked list. Separate explicit calls, duplicate bodies, explained clusters and suppressed children. A cluster needs three
  owners. A repeated site in one caller counts once toward that threshold. Check every owner, whole run and extra occurrence.
  Inspect overlapping windows separately. Names in the rendering can be lossy. Use values, path, owner, byte span [start,end)
  and source digest. Recover full text from the file when clipped. Compare the raw spelling to the native stream.
- Reject changed receiver, overload, sign, width, guard order, volatile reads, changed argument or repeated evaluation.
  Check aliasing and side effects even in ordered results. Exploratory results can omit a return conversion or have parse gaps.
  Do not promote an unresolved macro, conversion or unsupported region. In the UI example, compare each RefreshObjects argument
  with the helper. Record an explicit abstention if any material binding is unknown.
- Consider a macro, ordinary handwritten repetition and compiler expansion before proposing a shared function.
  An occurrence establishes a source lead only. Verify native owners, exact extents, instruction order, signed addends,
  receiver and caller effects in ordinary objects. Distinguish an indirect slot from a resolved callee.
  Use [VC6 inline evidence](../vc6-inline/SKILL.md) only on supported VC6 inputs. A trace describes this reconstruction.
  Never transfer its decisions to VC5.
- For an authorized isolated experiment predeclare a falsifier and check the whole affected unit and consumers, frames, data,
  bindings and exact losses via the [ordinary gate](../matching-gate/SKILL.md). A wrapper can survive and change its caller.
  Retain contrary results. Do not edit game source or infer original authorship from this search.
