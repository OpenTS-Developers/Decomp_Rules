# Export repair: jump tables, data and relocations

Part of [export repair](SKILL.md). Read its baseline section first.

## 3. Include jump tables in the owning function's export

For every indirect dispatch, recover the guard, bias, default, index width, entry count/width and destination encoding from instructions and table bytes. Inspect both a byte/word index table and its pointer table where present. Verify every case/default destination and shared dispatch use.

A jpt label or standalone contribution is a review signal, not proof of a separate source module. Ensure confirmed compiler-generated switch storage is owned/exported with its function's translation unit. Record which function/dispatch owns each table and any genuine sharing.

Merge an adjacent table allocation with function storage only when layout, storage kind, section and ownership support it. Otherwise retain a separately proved
internal storage range in the same owner/module. Multiple switches or detached storage can require distinct ranges. Do not merge tables by naming prefix,
adjacency, or score alone.

Compiler-generated switch storage belongs to the owning function's `.text` storage, not a standalone comparison data object or function symbol. Keep executable
spans distinct from storage spans. The reference export emits no standalone table symbols or object joins for it; compiler-emitted local labels remain
untouched in rebuilt objects. Preserve internal native identities and analysis labels as evidence rather than inventing exported source objects.

Absolute pointer entries require independently checked address relocations; byte/word indices are not DIR32 fields. Relative-offset tables need their actual encoding checked; the current diffzilla supports only four-byte dir32/rel32 relocations. Do not relabel an unsupported encoding to force acceptance. Keep the unsupported case explicit.

After repair, verify table bytes, dispatch-to-table references, every emitted entry relocation, case targets and default/continuation paths.

## 4. Correct data position, size, name and ownership

For every relevant global, array, string, constant pool, vtable, RTTI/EH record, local static and table, establish its original start, extent, storage kind, alignment and translation-unit ownership. Use accesses, initialization, stride/count, terminators, vtable slots, incoming references and rebuilt definitions together.

Use the correct original RVA and exact compiler-emitted name for a proven corresponding definition. Inspect the resulting COFF symbol and its Data extent in the diffzilla diff: an optional native Data size alone is not emitted as a size auxiliary by the current writer. Where needed, split independently proved object boundaries and preserve intervening padding as separate storage; otherwise a short literal can absorb alignment bytes up to the next symbol. Match local/external binding, array/structure size and section placement. Compiler object offsets are not original-image RVAs. An interior-field pointer is not automatically an object start. Do not absorb a neighboring equal-valued constant, string, padding or global to improve data comparison.

Separate initialized .data from virtual-only BSS. BSS has reserved size and no original file payload. Equal zero values, or a relocation that matches only because its target holds the same data (diffzilla's `data-value` relocation criterion), cannot establish BSS identity, size or addends.

Synthetic image-wide storage groups are coverage scaffolding. Transfer proven per-module objects into their real module, splitting the old allocation without losing or duplicating coverage. One user/xref does not prove exclusive ownership; leave unsupported attribution explicit. Genuine shared/pooled objects keep one physical owner with appropriate external references.

Audit every reference anchored on a moved/resized object. Before changing an anchor RVA, save each intended original destination; changing that RVA with the old addend moves the binding. Update addends/targets in the same edit group to preserve the verified destination.

## 5. Correct relocation anchors and offsets

Audit both ends: the physical source field belongs to the contribution containing all four bytes, and the target ID denotes the intended function/data object or explicit contribution anchor. Source is the field RVA, not the opcode RVA.

Recover the original destination independently:

- DIR32: decode the original absolute DWORD and normalize its VA using the image base.
- REL32: field RVA + 4 + signed 32-bit displacement.

Resolve the saved anchor RVA plus signed addend and compare with that recovered destination. Check instruction encoding, import/IAT identity, array element/field offset and control-flow target. Never accept a data-looking DWORD solely because its value falls in the image.

Flag references whose destination lies outside the selected target's extent. When a broad/wrong anchor is standing in for a different object, rebind to the actual symbol or contribution containing the destination and recompute the byte addend. Prefer a proven semantic symbol over an arbitrary neighboring allocation anchor.

Out-of-range addends are not automatically errors. End-of-array/one-past pointers, legitimate negative offsets and other verified anchor relationships can be correct. Document these exceptions; do not rebind to the next object merely because its address equals an array end. Unknown target extents cannot establish containment.

Native rebind preserves the current intended destination, not automatically observed_target. Use it when the destination is already correct and only the anchor is wrong. If the current destination is wrong, explicitly repair target/addend using verified original bytes through a relocation edit. Preserve observed_target and provenance; do not rewrite observations to hide a mismatch.

Audit relocation completeness as well as existing rows. A direct E8 call to a known function entry can be left unrelocated by discovery when caller and callee share a contribution. Its raw relative destination may be correct while the comparison reports the call as a mismatch because it lacks a symbolic relocation. Independently decode the original instruction and verify the target identity, then add an accepted REL32 record at the four-byte operand if the comparator/compiler object requires it. Check all equivalent calls, including recursion, and independently decoded E9 tail transfers to distinct known function entries. A transfer within the same function is not automatically a missing symbolic relocation. Internal EH/assembly subroutine calls can legitimately target a local block within the same function rather than a separate function entry; preserve and document those when supported by disassembly. Do not blanket-relocate intrafunction jumps, byte indices, call/pop idioms or unknown destinations. A byte-verifier pass over existing records does not prove missing-relocation coverage.

Boundary edits can affect bindings to contribution anchors. Use native merge/split semantics and verify the resulting addends. Reject unsupported/false candidates with a reason, retain their evidence, and do not mass-accept new scan results. Active unresolved fields must be resolved before an affected export is claimed valid.

## Other required fixups

Check symbol kind and binding, undefined externals versus local definitions, duplicate/same-address identities, thunks and folded aliases, section names/storage flags, missing/overlapping allocation coverage, incorrect source module attribution, import decoration, and compiler-generated initializers or EH storage.

Keep alignment unknown until supported; export's alignment-1 fallback is not recovered compiler alignment. The current writer does not support COMDAT selection/common symbols; record the limitation rather than inventing metadata. A Data label in executable storage must not inflate the function inventory. When compiler evidence identifies an EH code label, retain a local Data/label identity and explicit provenance, and audit code placement separately. The writer emits local class3 rather than compiler label class6; record that limit. FS-relative constants such as __except_list require fixed-value symbol support (absolute-reference support in the current diffzilla writer). Verify the confirmed instruction form and CRT value; use no image RVA, allocation or storage credit for a zero segment offset.

Do not change original bytes, use invented stub behavior to claim a reconstruction/match, filter troublesome symbols, suppress genuine diagnostics, or adjust metadata solely for a score. Explicit incomplete owner-module stubs follow [names and source](../../core/names-and-source.md#own-declarations-and-incomplete-bodies) and contribute zero while their original target functions remain in the matching denominator.
