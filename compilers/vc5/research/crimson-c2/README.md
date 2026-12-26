# Crimson C2 research: applicability and lookup

This is a locally written adaptation of banteg/crimson's compiler research at revision
`a4c02f0cc4b1fb75bcbc5dc624dcad3bfd30ea66`. It supplements
[compiler patterns](../../rules.md); it does not replace the inherited Sun evidence or validate it on VC5.

## Compiler identity and evidence status

| Profile | Status here |
| --- | --- |
| Crimson `msvc6.5`, C2 12.00.8966 | External research target; the directory nickname is not a separate Microsoft version guarantee |
| C2 SHA-256 | `d50100ac2380d58f3f6f756961fb1319d35f5248e5fa6cafb866ca657e5dda4a` |
| Dune installed CL 11.00.7022 | Our VC5 candidate toolchain; not the backend researched upstream |
| Dune original compiler/flags | Establish per module; Developer Studio project format is not compiler identification |
| Local VC5 probes for this adaptation | None |
| Local Dune comparisons or behavior tests for this adaptation | None |

The C2 hash is read from the captured upstream `profile.json`, not measured from a compiler downloaded or executed here.
Upstream compiler addresses and private structure offsets describe that C2 image, not Dune addresses or portable MSVC ABI.

Use these labels within this supplement:

- **Upstream static:** a mechanism recovered by inspecting the pinned backend; not necessarily exercised by a trace.
- **Upstream measured:** the upstream notes report a probe, trace, or matching experiment. We inspected the account, not reran it.
- **Hypothesis / negative:** a proposed explanation or a failed family of experiments, with its actual limits retained.
- **VC5-tested / Dune-confirmed:** independent local checks with recorded components, flags, source and outputs are cited where available.

A measured upstream result is stronger evidence for that build than a static hypothesis, but neither establishes transfer to VC5.
Numeric limits and ordering keys below are version-scoped. Do not silently add them to the generic rules as invariants.

## Choose a topic from the mismatch

| Observed difference | Read | First question |
| --- | --- | --- |
| Registers rotate after an apparently unrelated edit | [Allocation](allocation.md) | Did definitions, call crossings, pressure or aliasing change first? |
| Same operations, different stack homes or frame size | [Allocation](allocation.md) | Which memory references and interference exist at layout time? |
| Unexpected stores after promotion or apparently dead home stores | [Allocation](allocation.md) | Is this demotion, a spill, or a real source store? |
| Grouped versus interleaved aggregate loads/copies | [Allocation](allocation.md) | Did alias classification change dependence edges? |
| Biased loop cursor, moved setup or extra guard | [Optimisation](optimisation.md) | Which IV and preheader survive? |
| Reversed condition, copied tail or moved shared body | [Optimisation](optimisation.md) | Is this graph ordering, cross-jumping or late duplication? |
| x87 loads/spills or nearby integer stores | [Optimisation](optimisation.md), [allocation](allocation.md) | Did expression order change first? |
| SIB base/index or two-call evaluation order swaps | [Optimisation](optimisation.md) | Which expression ranks and context-dependent identities changed? |
| Header edits affect unchanged functions | [Frontend](frontend.md) | Which ID pool changes, and is the effect repeatable? |
| Array constructor countdown or compiler-generated initializer | [Frontend](frontend.md) | Is the loop a generated helper expanded by C2? |
| Persistent residual | [Frontend](frontend.md), [tracing](tracing.md) | What failed, and which stage could distinguish the remaining causes? |

The detailed pages retain exact upstream citations and distinguish explanations from source interventions. Load the relevant section,
not the entire capture, into a task's context.

## Working procedure

The procedure for using this research, and its limits, are normative and live in
[the VC5 pack rules](../../rules.md#external-backend-research).

## Reuse terms

No LICENSE/COPYING file was found in the complete pinned tree, no license field was found in its root `pyproject.toml`, and GitHub's repository
license endpoint returned HTTP 404. That is not proof of permission or of the absence of terms elsewhere.
This supplement is independently phrased factual analysis with attribution and pinned citations; upstream prose/code is not vendored.
Establish applicable permission before copying/publishing upstream code or text.

## Primary upstream references

- [Compiler index and pipeline][index]
- [Trace preservation contract][trace]
- [Exact hash and hook profile][profile]
- [C2 annotations][annotations]

[index]: https://github.com/banteg/crimson/blob/a4c02f0cc4b1fb75bcbc5dc624dcad3bfd30ea66/tools/match/c2/compiler/README.md
[trace]: https://github.com/banteg/crimson/blob/a4c02f0cc4b1fb75bcbc5dc624dcad3bfd30ea66/tools/match/c2/README.md
[profile]: https://github.com/banteg/crimson/blob/a4c02f0cc4b1fb75bcbc5dc624dcad3bfd30ea66/tools/match/c2/profile.json
[annotations]: https://github.com/banteg/crimson/tree/a4c02f0cc4b1fb75bcbc5dc624dcad3bfd30ea66/analysis/binary_ninja/c2
