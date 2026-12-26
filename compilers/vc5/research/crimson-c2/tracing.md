# Compiler-stage diagnosis and the limits of the upstream tracer

Scope: external C2 **12.00.8966** research at `a4c02f0cc4b1fb75bcbc5dc624dcad3bfd30ea66`.
Read [applicability](README.md) first. The VC5 tools use their own hooks and decoders.

## Diagnose the stage before choosing a source experiment

**Evidence: upstream static pipeline analysis**, with selected later notes reporting trace confirmation.
The pipeline gives a useful order of investigation even without instrumentation:

| Fingerprint | Likely stage to investigate | Supported experiment / limit |
| --- | --- | --- |
| Changed tree or repeated computation | Early optimization/propagation | Restore evidenced expressions/helpers; registers cannot identify source |
| Changed loop entry, guard or pointer anchor | CFG and IV reduction | Test indexed/pointer forms; preserve zero-trip and exit behavior |
| `lea`/`add`, width, magic divide or dispatch | Lowering/address selection | Check promoted types, flags and complete dispatch geometry |
| Different registers or new spills | Allocation/call crossings | Compare definitions, lifetimes and pressure, not declaration order |
| Same objects, different stack offsets | Frame packing | Count references at layout time, not only in final disassembly |
| Merged tails or reversed branches | Jump optimization/block movement | Check actual destinations and cleanup semantics first |
| Integer stores move near x87 | Scheduling/dependencies | Separate x87 sequence from integer scheduling and alias effects |
| Only displacement/branch encoding differs | Final emission | Normalize logical slots, branch ranges and padding before inventing missing operations |

In this backend, `/Og` gates the main global optimizations and late block movement/scheduling; `/Ot`, `/Oy`, CPU targeting,
`/Op` and exception options affect different decisions. The index reports that some lowering and allocation passes still run without `/Og`.
Do not treat `/Od`, `/O1`, `/O2`, or a pragma as a single portable switch for every internal stage.

Source: [pipeline and gates][index]. This is a diagnosis map, not proof of VC5 pass ordering or original Dune flags.

## Internal records are not source objects

**Evidence: upstream static analysis.** C2 distinguishes instruction tuples, operands, memory effects, labels, blocks and symbol records.
Base/index sub-operands can count as uses even when the eventual instruction looks like one memory reference. Conversely, marker tuples and
memory-effect records need not emit instructions. Object arenas/free lists permit record-address reuse; an operand may also be cloned when
attached to another tuple. These facts explain why final instruction counts or raw pointer equality cannot reconstruct the earlier IR graph.
Use this vocabulary when reading donor traces, not as a Dune structure layout or evidence of original source variables.

Source: [core IL model](https://github.com/banteg/crimson/blob/a4c02f0cc4b1fb75bcbc5dc624dcad3bfd30ea66/tools/match/c2/compiler/core.md).

## What the upstream observer actually promises

**Evidence: documented implementation contract**, supported by the captured implementation/test and historical validation account.
The upstream tools freeze input source/headers and frontend streams, then compare ordinary compilation, wrapped compilation,
standalone replay and observed replay. A successful run requires whole COFF equality except timestamp bytes 4–7, unchanged streams,
and a separate native-matcher check. Withholding the expression stream must fail without an object.

The profile defines 12 pass-boundary hooks and 17 allocation callsites. Recorded events include instruction opcodes, flags, raw line labels,
operand chains, temporary-descriptor words and function/hook occurrence identities. The observer checks patched CALL destinations and preserves
registers/flags. Its bounds are 16,384 nodes per snapshot and 16 operands per chain; exceeding a limit fails rather than truncates.
The reduced `--passes-only` scope omits repeated allocation observations while retaining preservation controls.

The upstream execution environment depends on its exact compiler, runner (`wibo`) and generated import inputs. Hash rejection is intentional.
The private node layouts, hook RVAs and descriptor meanings are not reusable just by rebasing a different C2 DLL.

Sources: [trace guide][guide], [profile][profile], [trace implementation][implementation], [replay implementation][replay], [tests][tests].
No claim here that we reran those controls or reviewed every implementation branch.

## Interpret observations conservatively

- The first differing observed event is not necessarily the first causal decision. An unobserved earlier pass may have changed it.
- A recorded line label is not a native address and may be relative to a function/inline context. Establish that mapping explicitly.
- Descriptor fields have phase-dependent meanings. An early arena pointer can occupy a word later interpreted as an allocation cost.
- Temporary addresses can be recycled. Compare event-local relationships; equal addresses across snapshots do not establish continuous identity.
- Source changes can alter emission order. Matching function ordinals or hook occurrences does not by itself prove correct function pairing.
- Equal shape signatures do not prove equivalent semantics. Ordinary signatures omit alias-class and scheduler-dependency graph information.
- Digests support reproducibility, not authentication. Compiler observation/intervention earns no source-body or matching credit.

Sources: [trace limitations][guide], [repeat/mutation controls][validation].

## A distant alias cause can look like a local scheduling defect

**Evidence: upstream measured account**, not reproduced here. The historical spawn case reports that extra value temporaries changed alias-class
capacity, collapsing previously distinct field-store classes and adding scheduler dependencies. Three delayed constant loads were therefore not
explained by simply moving nearby stores. Reported base-class counts were 448, 538 and 469 for three specific source variants; these counts are
not a portable formula or a target budget. The case reports exact encoded-body/reference matching separately from finite execution coverage.

For our work, inspect evidenced aggregate construction, field access and lifetimes when a local instruction-order residual resists explanation.
Do not manufacture locals or aliases to cross a compiler threshold. Conversely, an exact local probe cannot establish that the full translation
unit has the same alias environment. Ordinary operand traces may be insufficient; a proposed deeper observer must collect the missing graph facts.

Source: [historical alias/scheduler case][spawn]. Only the README was captured; its full trace graphs/results were not independently validated here.

## Extending VC5 observation

Use the [VC5 tracers](../internals.md) in `toolkit/vc5il/` and `ws slots` for frame packing. When extending the tools, follow these checks.

1. Pin and identify the actual target backend and its matching frontend streams, structures and calling conventions.
2. Recover hooks from that backend; verify every original destination and fail closed on mismatches. Never reuse the donor offsets as VC5 facts.
3. Run legacy tools only through our checked launcher, with private source/object/PDB outputs and no active-reference publication.
4. Require unchanged whole objects across normal/capture/replay/observation, accounting explicitly for timestamps, plus a missing-stream failure control.
5. Include separate repeat builds, changed-source detection, wrong-hook rejection, malformed/truncated input controls and multi-function pairing checks.
6. Keep observation separate from compiler interventions. Retain failures and narrow scope; do not alter compiler outputs to obtain reconstruction credit.

Use bounded checked source probes and original-operand comparisons. The upstream scripts remain research data, not installed tools.

[index]: https://github.com/banteg/crimson/blob/a4c02f0cc4b1fb75bcbc5dc624dcad3bfd30ea66/tools/match/c2/compiler/README.md
[guide]: https://github.com/banteg/crimson/blob/a4c02f0cc4b1fb75bcbc5dc624dcad3bfd30ea66/tools/match/c2/README.md
[profile]: https://github.com/banteg/crimson/blob/a4c02f0cc4b1fb75bcbc5dc624dcad3bfd30ea66/tools/match/c2/profile.json
[implementation]: https://github.com/banteg/crimson/blob/a4c02f0cc4b1fb75bcbc5dc624dcad3bfd30ea66/crimson-re/src/crimson_re/match_c2.py
[replay]: https://github.com/banteg/crimson/blob/a4c02f0cc4b1fb75bcbc5dc624dcad3bfd30ea66/crimson-re/src/crimson_re/match_c2_replay.py
[tests]: https://github.com/banteg/crimson/blob/a4c02f0cc4b1fb75bcbc5dc624dcad3bfd30ea66/tests/test_match_c2.py
[validation]: https://github.com/banteg/crimson/blob/8407308af2dcb1c1c15352f39f76b0cbfea900f3/tools/match/evidence/c2-trace-generalization-2026-09-13/README.md
[spawn]: https://github.com/banteg/crimson/blob/8407308af2dcb1c1c15352f39f76b0cbfea900f3/tools/match/evidence/spawn-exact-2026-09-13/README.md
