# Export repair: names and bounds

Part of [export repair](SKILL.md). Read its baseline section first.

## 1. Correct linkage names and symbol identity

Use the exact raw linkage spelling emitted by the verified compiler for the corresponding entity. Confirm the entity and ABI first: class/namespace, overload, parameters, return type, calling convention, qualifiers and receiver. Do not rename a reference to match an incorrectly declared source function. Do not construct a decorated name by textual substitutions.

Update the canonical native symbol name after identity is established; keep its stable ID. Preserve the prior IDA/workbook spelling as an alias and retain its capture/provenance. Alias/evidence updates need a supported auxiliary-metadata API; the current TOML edit reader has no alias operation. If that API is unavailable, preserve the old spelling in the repair record and capture and explicitly record the pending alias update.

Auxiliary source/alias/evidence record cells use one-based numeric provenance indices bounded by source.records; put descriptive keys in labels/details, not record cells. Retain withdrawn guesses as clearly historical evidence.

Keep name, display_name and aliases distinct. Pairing a symbol with another name only for one comparison (`diffzilla diff --base-symbol LINKAGE`) can test correspondence but is not a completed canonical-name repair. Imports need the compiler's actual decorated __imp__ spelling, checked against the original import slot and API/ordinal identity.

Scope compiler-generated local names to their module/object. _$E1 in two objects does not identify the same initializer. Anonymous/local labels, constructors/destructors, compiler helpers and vtables require the same evidence. An IDA naming convention does not prove a compiler family.

Retain one original body identity for genuinely folded/shared bodies and record multiple source counterparts. Do not duplicate original bytes or count each alias as another function. A helper with no established original out-of-line counterpart stays unresolved; never pair it solely to remove an unmatched entry.

## 2. Correct function bounds and code ownership

Separate executable function spans, symbol extent, and contribution storage extent. A contribution can contain several functions or instructions plus owned
switch storage. Changing symbol.size does not resize its contribution. Inspect the actual writer version, COFF function-size auxiliary and function-storage
annotations: comparison storage can include owned padding/tables while progress weights retain the executable extent. Never inflate executable coverage to
absorb storage.

Verify starts and ends through control flow and original bytes. Include reachable cases, cleanup/EH paths, detached blocks and confirmed shared tails. Stop at unrelated function entries, unrelated storage and genuine boundaries. Neither the first return nor the next IDA function alone proves the correct end.

For a short bound, restore the proven omitted spans. For a long bound, separate unrelated functions/data, padding and neighboring ownership. Preserve alignment/padding as storage where appropriate, without calling it executable behavior. Clear or correct unsupported size knowledge rather than inventing an exact extent.

Use explicit separate allocations for noncontiguous storage when needed. Do not claim the entire intervening interval just because IDA attached a remote chunk. Shared tails have one physical owner with verified references from all users.

Split/resize/merge or reassign contributions and symbols as supported by the native edit API. Repair source-field ownership and incoming anchor bindings in the same atomic group. Never split through an instruction or four-byte relocation field. The discovery API stops at existing allocations; a proposal clipped at a bad old bound is not independent confirmation of that bound.
