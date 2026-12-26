---
name: module-data
description: Load for a module pass or data-region coverage batch (data/BSS inventory, ownership, pointer bindings and static initializers).
---

# Module data and static initializer pass

Storage-bound, padding and data-order policy: [data layout](../../core/data-layout.md).

Every module pass covers data as well as functions. Report coverage separately. A 100% function score does not establish module completion.

## Inventory and ownership

Inventory initialized data, BSS, file/local statics, literals/pooled constants, tables, vtables, RTTI/EH storage, generated initializer/destructor code and registration pointers in both fresh rebuilt objects and the original image. Include candidates still in synthetic storage groups. Record VA, extent, raw linkage, storage/section, alignment evidence, references, owner evidence and status.

Recover boundaries using accesses, initialization/destruction, stride/count, terminators, reference clusters and rebuilt layout. Distinguish object bounds from contribution bounds. A module can own disconnected contributions; adjacency or one xref does not establish ownership. Shared/pooled objects retain one physical identity.

Create/split contributions for proved objects, repair incoming target/addend bindings atomically and export with supported ownership. Do not assign an arbitrary owner for a score or swallow intervening data/padding. Audit neighbors and preserve original bytes/BSS coverage.

## Compare data explicitly

Compare expected/emitted symbol sets, binding, sections/storage, initialized bytes, BSS sizes, extents, alignment/padding and every pointer identity/addend. Masked equal bytes do not establish pointer identity. Unknown sizes, inferred COFF extents and unsupported COMDAT/common-symbol metadata remain visible.

Report paired/unpaired data, missing/extra storage, uncertain ownership and order differences. Keep data percentages separate from code.
Investigate object order only where the game requires it. Test declaration order, pooling, section sorting and linker layout separately.

## Static initialization

Treat initializer bodies and .CRT registration records as required module work. Recover their original COFF subsection from startup table bounds, the target runtime sources and rebuilt object relocations. A linker may merge .CRT into .data, so the executable section name alone does not establish the original subsection. Carve verified logical ranges through supported diffzilla edits; preserve RVAs, bytes, module ownership and relocation targets. Do not rename an entire PE data section or guess other CRT groups. Recover object, constructor/destructor, stores, registration and entry/tail boundaries from original bytes and callers. Folded helpers still need correspondence.

A dynamic-initialization declaration can affect initializer placement among functions. Place it at a candidate source position, rebuild with the actual compiler/flags and inspect initializer code and .CRT relocations. Record the observed order separately from original linker order; this is a source-layout experiment, not a compiler-wide guarantee.

Do not hand-code _$E wrappers or fabricate classes/constructors to eliminate unmatched initializers. Unknown initializer bodies, objects and registration entries remain open until independently recovered.

## Finish record

Report code coverage, data inventory/coverage, initializer coverage, boundary/owner evidence, fresh export digest/ID, operand verification and gaps. Use private scoped reports while iterating; recheck dependencies before selecting a project-wide export.
