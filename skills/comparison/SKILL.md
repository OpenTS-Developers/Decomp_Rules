---
name: comparison
description: Load before reading a diffzilla comparison, choosing comparison options, or editing diffzilla project metadata.
---

# Comparison tools and diffzilla

The evidence rules for judging a match are in [comparison and correctness](../../core/comparison.md). This skill covers the tools.

## Which column is the original

The original side is the image and the diffzilla project's reference; the rebuilt side comes from the game's `project/diff.toml`: `rebuilt_root`
plus each `units.<id>.object_path`. diffzilla labels the sides `original` and `rebuilt` in text output; JSON fields use `target_*` for the original
and `base_*` for the rebuilt side. Read the labels; a column's position is not inherently the original.

## Running a comparison

diffzilla is the comparator. `ws compare GAME` scores every unit, `ws compare GAME --unit MODULE` one module (e.g. `code/memory`) of the canonical
build, and `ws unit GAME MODULE [--worker NAME] --compare` builds one module and scores it (`diffzilla diff --unit`) with the rows that are not
exact. Keep a consistent reference snapshot for source A/B experiments.

Comparisons use compiler linkage names directly. Do not add `symbol_mappings` to hide naming or ABI differences (see [core](../../core.md#quality-floor)).

## Using diffzilla safely

Every matching task follows [export repair](../export-repair/SKILL.md). Repair proven canonical naming, function/table/data ownership and
relocation defects; a temporary symbol mapping alone does not finish a native-name repair.

Imported IDA names, primary extents, chunks, xrefs and spreadsheet progress are evidence. They do not establish native storage ownership or
accepted relocations.

In the current diffzilla:

- New imported functions/data can remain ownerless.
- Supported imported field hints are independently checked and remain unresolved until reviewed.
- Contribution ranges own storage; an optional symbol size does not resize ownership.
- Shared/discontiguous chunks need explicit review rather than one guessed enclosing range.
- References require a binding to the intended symbol/contribution anchor and addend.
- Check, Save, Export, comparison and correctness verification are separate operations.
- Unresolved active references block the affected export; an unknown alignment remains unknown even when export uses a warned fallback.
- Exports use the saved snapshot and verify the original image identity. Creating a comparison package does not run a comparison.

Consult the project format, IDA interchange and export package references for the installed diffzilla version.

## Live diffzilla edits

When the diffzilla MCP tools are attached, prefer them; otherwise use the supported CLI. Setup and checks: `toolkit/mapper-mcp-README.md`
in the [Decomp_Workspace](https://github.com/OpenTS-Developers/Decomp_Workspace). Reopen the client to load new tools into an existing catalog.

1. Query capabilities. Open the verified project/image and create an independent draft.
2. Inspect dependencies. Apply a small reviewed group with its generation guard.
3. Preview/check, then commit with an operation ID.
4. Pin the saved snapshot, export the module to a new private directory and compare functions AND data against the rebuilt object.

After a lost commit reply, check `operation.status`; never blindly replay an unknown publication. Review conflicts and rebase a stale request on
current metadata explicitly; never bypass the digest or generation guard. Coordinate overlapping allocations, module boundaries, shared objects and
structural, predicate or auxiliary-table edits. Private exports and module comparisons do not change the active-reference manifest. Native
transaction receipts and Git commits are distinct records.
