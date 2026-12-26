# Core rules

These rules apply to every reconstruction and matching task on 32-bit x86 C and C++ built with Microsoft Visual C++ (VC5, VC6).
Load this file always. Compiler knowledge and procedures live in separate files listed below.

## What to read next

| When | Read |
| --- | --- |
| Every reconstruction or matching task | [Names and source ownership](core/names-and-source.md), [source conventions](core/source-conventions.md), [the workflow skill](skills/workflow/SKILL.md), [module data](skills/module-data/SKILL.md), [export repair](skills/export-repair/SKILL.md) |
| Reading IDA output, inferring types, recovering helpers | [Analysis](core/analysis.md) |
| Data, storage bounds, record layout or padding | [Data storage and record layout](core/data-layout.md) |
| Judging a match, relocations or tests | [Comparison and correctness](core/comparison.md) |
| A game line's shared rules | The line pack named by the game profile: [Tiberian Sun line](lines/ts/rules.md) |
| Compiler patterns and residuals | The pack named by the game profile: [VC5](compilers/vc5/rules.md), [VC6](compilers/vc6/rules.md); always the [shared findings](compilers/msvc-common/README.md) |
| A specific procedure | The skill in [skills/](skills/) whose description fits |

## Core rules

1. Reconstruct behavior from the original image before optimizing the match. Verify control flow and operands in disassembly; pseudocode and prior
   audit verdicts can be wrong.
2. Establish the executable identity, compiler components, flags, headers, runtime libraries and module boundaries. Similar compilers are not
   interchangeable. Establish the target toolchain per module.
3. Search the current source and verified sibling implementations before writing a new body. A sibling is a useful hypothesis, not proof that the
   target is identical.
4. Use the target compiler's supported C/C++ dialect. C++98-era source is the baseline; legacy extensions and quirks must be confirmed with that compiler.
5. Preserve observed effects: call receivers, call count and order, RNG reads, widths, signedness, pointer advances, branch conditions, stores,
   destruction and failure paths. Reproduce confirmed original defects; keep intentional fixes distinguishable.
6. Recover source-level helpers, operators, constructors, accessors and macros when evidence supports them. A compiler expansion is not automatically
   hand-written source.
7. Prefer structured control flow. Neither a pseudocode goto nor a duplicated machine block proves that the same construct existed in source.
   A `goto` is allowed only where it matches retail and no natural structured form does (see [style](#style-and-documentation)).
8. Make each matching experiment answer a concrete source-shape question. Change one uncertain cause at a time, rebuild and inspect a fresh comparison.
9. Record the score, sizes, instruction counts, frame layout, symbol coverage and unresolved operand differences. A displayed 100% is not an
   independent proof of correctness.
10. Recheck affected callers after helper or header changes. Preserve verified exact functions; explain any regression instead of trading it for
    unrelated partial gains. A drop of over one point, or from above 99% to below 95%, is reported with its cause; the change is not
    clean until it is fixed or the maintainer accepts it.
11. Keep unknowns explicit. Promote a semantic name or type after independent evidence agrees; keep facts, hypotheses and uncertainty separate.
12. Record a residual with its evidence and failed experiments. Stop when further work lacks a useful hypothesis, without calling an untested source
    shape impossible.

## Quality floor

These always hold:

- Keep original image bytes intact. IDA names, types and extents are analysis evidence; they do not establish diffzilla ownership or accepted relocations.
- No invented bodies. An incomplete body is an explicitly marked stub that scores zero (see [ownership](core/names-and-source.md#own-declarations-and-incomplete-bodies)).
- No `symbol_mappings`. Active comparisons use compiler linkage names directly. Repair proven canonical names or source contracts and record any
  unresolved difference. Folded counterparts stay in the identity ledger with one original body.
- Put the original VA comment above every recovered definition, and keep definitions in ascending original VA within each source module
  (see [address comments and order](core/names-and-source.md#address-comments-and-definition-order)).
- Preserve original behavior, including confirmed original defects. Track behavioral verification separately from matching progress.
- Include reordering requires a measured gain. Use `volatile` only as a last resort and mark it with the game's reconstruction marker.
  Each `__asm` case needs maintainer approval. See [workflow](skills/workflow/SKILL.md#run-an-experiment).
- A header constant copied per unit keeps one definition; replicated groups cover the copies. Report a missing group, never copy it.
  A line pack that restores header constants (the [Tiberian Sun line](lines/ts/rules.md#header-constants-and-rtti)) replaces this rule.
- State unresolved gaps explicitly. Explicit unknowns are better than invented semantics, padding, enum values or ABI contracts.
- When new evidence clarifies semantics, refine provisional types and dummy names and remove casts caused by weak contracts. Keep corrections
  scoped, preserve ABI, layout and old-name evidence, and leave genuinely unknown fields explicit. After verifying the actual receiver, offset and
  width, prefer an evidenced member spelling over a generic inferred field name; a local snapshot need not share that spelling.
- Prefer flat, measured record fields with explicit unknown gaps. Do not accumulate nested whole-lane structs or unions to keep provisional raw
  aliases. Migrate consumers to canonical fields and keep old names and geometry in evidence. Keep primitive unions only for genuinely overlapping
  interpretations or a documented temporary migration. Verify sizes, offsets, access widths and signedness; no global packing, bitfields, or
  accessor/cast substitutes.
- Recover evidenced inline or linker-discarded helpers during owner passes, including diagnostic-named accessors and mutators. Verify the actual
  receiver, operands and repeated expansion sites; a string alone does not prove a declaration or a discarded body. Test sensible helper shapes with
  the checked compiler when they explain a concrete matching fingerprint. Distinguish inline-site evidence, discarded-body hypotheses and surviving
  or folded identities. Do not invent original VAs, duplicate physical-function coverage or add arbitrary helper variants for a score.

## Where a finding was seen

VC5 and VC6 differ, and so do their builds and flags. Every compiler finding therefore has a `Seen on:` line with the compiler, the game and, for a new
finding, a function that shows it:

- `Seen on: VC5 (Dune 2000; setup.cpp, ReadSmokeData)`: measured with that game's checked toolchain. Anyone can rebuild the function and look.
- On any other compiler the finding is untested. Test it on the target before relying on it, then add the target to the line.
- `Reported for VC6 12.00.8966 by Crimson`: external research, not reproduced here.
- Name the service pack or flags when the finding depends on them.

Findings that may help both compilers go in [msvc-common](compilers/msvc-common/README.md), findings about one compiler's internals in its own pack, and facts
about one game in that game's repository. Many older entries name no function; add one when you work on the entry.

## Style and documentation

- Follow the local source style and the game's style guide. Do not transplant Sun's mandatory `always.h`, `BASECLASS` typedefs, naming system,
  cast policy, comment boxes or property catalog into another game.
- Preserve imported comments, disabled source and copyright/license notices. Add reconstruction notes in a distinguishable local style.
  Document purpose and caller contracts. Keep experiments, name evidence and tool output in analysis notes. Do not fabricate original authorship.
- Reach a shared tail through ordinary control flow first: a nested `if`, `break`/`continue`, an early return, or a duplicated small guard
  block where the compiler probably merged identical blocks. Keep or write a `goto` only when it matches retail and the natural structured
  forms were tried and measured lower; record those forms and their scores.
- Keep comment density at the level of the surrounding file. Keep the VA comment, and add a short note only where behavior is surprising
  (width truncation, a preserved defect, a repeated read). Do not narrate what the original does. Fix outliers in a style pass over the change's own
  diff, not by re-polishing old code.
- Use a 160-column guideline for source, comments and prose. Do not force 80-column breaks or bulk-reflow existing files.

## Commits

Commit verified work in reviewable steps: build prerequisites, a coherent source/ABI correction, a mapping repair group, or a module
reconstruction. Preserve staged or unrelated user work, inspect the staged diff and run relevant checks. Record corresponding source and mapping
commits together when needed. Never push, publish or launch the game merely because a local commit succeeded.

## Maintaining the rules

A new compiler entry needs a visible instruction fingerprint, a candidate source shape, compiler/flag context, the measurement, a limit or
counterexample, and a `Seen on:` line. Merge repeated examples into the existing entry. Keep addresses and game-specific semantics in the game's
knowledge files. Replace a disproven claim; do not leave the old absolute rule active beside its correction.
