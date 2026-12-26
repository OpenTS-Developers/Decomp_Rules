---
name: export-repair
description: Load before interpreting any source mismatch, and whenever a reference export's names, bounds, jump tables, data or relocations look wrong.
---

# Repairing reference exports

Every reconstruction or matching pass audits the reference for the functions it covers and referenced data before treating a diffzilla mismatch as a source error. Repair proven metadata defects as part of that work. A successful export or byte reconstruction does not establish correct names, boundaries, object ownership, or semantic relocation anchors.

Consult the project format, edit request, CLI and export package references for the installed diffzilla version. Read [analysis](../../core/analysis.md), [switches](../../compilers/msvc-common/switches.md) and [comparison](../../core/comparison.md) for the evidence requirements.

The detailed repair steps are in two parts: [names and bounds](names-and-bounds.md) (steps 1–2) and
[tables, data and relocations](tables-data-relocations.md) (steps 3–5 and other fixups). Read the parts that apply to the defect.

## Establish a repair baseline

Record the original image hash/base, saved mapping digest, immutable export ID, assigned module/function IDs, rebuilt object hash, compiler/flags, and the diffzilla diff command and options. Distinguish VA, RVA, file offset, and COFF section offset. Native ranges are half-open: [start, end).

Inspect the original instructions and bytes, reachable blocks, switch dispatches, chunks, data accesses, and incoming/outgoing references. Inspect the rebuilt COFF symbols, sections, storage classes and relocations; a source identifier or demangled display name is insufficient.

Start a repair record in the project's excluded scratch area (`local/scratch/export-repairs/`). Record the defect, affected stable IDs, original and proposed values, independent evidence, and uncertainties. Cover affected neighboring objects and incoming references even when they belong to another module.

## Apply, export and verify

1. Inspect the latest saved digest. Prepare a scoped TOML edit request under `local/scratch/`, using schema_version = 1, that exact base_digest, a description and supported [[edit]] operations. Preview it and review every affected entity/file. These are technical validation steps, not a request for routine human permission.
2. Apply the atomic group using the native editor/CLI. Keep the receipt and before/after evidence. Do not edit generated COFF, joins, reports or diffzilla output to stand in for canonical repairs. Avoid direct canonical CSV rewrites when a supported operation exists.
3. Run image-backed check for the affected module's dependency closure; run a project-wide check for cross-module/boundary changes. Resolve new errors and account for remaining warnings.
4. Export the saved snapshot to a new immutable directory. Keep previous packages for comparison. Independently verify original bytes/BSS, symbol joins and relocation target/addend arithmetic, including references from other affected modules.
5. Inspect fresh diffzilla symbol rows (`ws compare GAME --unit MODULE` or `diffzilla diff --unit`) and inferred extents. Confirm all intended functions and data remain present/paired, tables are included, and no new function/data artifacts or duplicate coverage were introduced. Check full operands and identity; then rebuild/recompare affected units.
6. Update the active reference paths and audit export selection deliberately. The builder, reference refresher, link/matching audit inputs and immutable report identities must agree; merely producing a new package does not switch them. Refresh bindings/metrics after a canonical rename or structural edit. Do not combine headline totals from different reference snapshots.
7. Report repaired IDs/names/bounds/tables/data/bindings, saved digest/export ID, commands and verification results, coverage changes and unresolved defects. A score change caused by corrected extraction is not a source reconstruction improvement.

Function-owned switch storage is recorded through diffzilla's typed source/evidence metadata operations (`diffzilla_draft_apply`), not a separate
mutation method. The `function-owned-switch-storage` evidence kind (check its current version) names the exact owning function and proves the image
range, dispatch and entries; check and export revalidate it. Inspect the current supported grammar; unsupported padding/index forms remain explicit,
not fabricated extents or standalone table objects.

Keep scoped repairs in separate evidence directories. For live diffzilla edits (MCP drafts, generation guards, private exports), follow
[comparison](../comparison/SKILL.md#live-diffzilla-edits).

A task cannot claim a clean reference or exact match while a known relevant export defect remains. If evidence or tool support is insufficient, record the specific unresolved defect and its comparison impact, and continue independent work.
