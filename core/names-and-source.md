# Names, addresses and source ownership

Every contributor follows this policy. Useful names help readers; stable diffzilla IDs and original addresses preserve identity.

## Name evidence

Name every recovered entity. Prefer a name established by a matching PDB, verified shared-source implementation, RTTI, type library, export, debug string, or another identified original source. Record the source and correspondence evidence. A debug string or sibling-code name identifies only the entity actually proved, not all overloads or neighbors.

Otherwise choose a descriptive inferred name supported by behavior, types and callers. Record documented, inferred, compiler-generated or unknown separately. An IDA/workbook guess remains a guess. Rename a misleading guess when better evidence arrives; preserve the old spelling, stable ID, address and reason. Compiler decoration is not proof that an original name was known. Compiler-generated local suffixes can change after include/source edits. Re-read fresh COFF before publishing their canonical spelling, scope them to the object, and retain earlier aliases.

Use an address-based fallback only while a useful contract remains unknown. Prefer readable provisional names once the contract is understood; put uncertainty in the registry. Source identifiers, raw linkage spellings, display names and analysis aliases are separate fields. Read exact linkage from fresh COFF and update native names through supported operations after confirming identity/ABI. Preserve old aliases and provenance.

## Module provenance and diagnostic names

Identify the author/library family before applying a naming convention. A project can combine game code, borrowed libraries, integration around SDK interfaces, and CRT/third-party code. Verified donor/API names take precedence over a neighboring family's prefixes; a shared build path or modern license banner does not authenticate every declaration.

When using diagnostics, keep four facts separate: verbatim literal and storage location, correspondence to the actual entity, selected source identifier with its evidence status, and fresh compiler linkage. Current IDA/workbook labels are analyst claims unless independently established, even when they look decorated.

A direct xref can come from a copied diagnostic, inlined method, constructor, allocation label or serialized/config property. Check the consumer, receiver, accesses and full path before naming the containing function/class or inventing an out-of-line helper. Config keys require record/consumer/address checks. Do not turn format specifiers, resource keys, diagnostic context, malformed qualification or a prefix's guessed expansion into declarations.

Preserve attested casing and typos in the evidence. Distinguish a documented literal from a proven source identifier where text is contradictory or copied. Prefixes do not establish types, qualifiers, storage, ownership, enum declarations or values. A bounded negative search remains a bounded result.

Read the target's family-specific naming guide (named by the game profile) before introducing or changing names. Apply the evidenced family convention, keep donor/API spellings, and distinguish literal evidence from entity/ABI correspondence. A prefix or diagnostic does not justify a mass rename. Keep game-specific conventions in that guide, rather than promoting them into VC5/VC6 compiler rules.

## Keep IDA in sync

At each verified module checkpoint, synchronize proven names and contracts into the IDA database for the same original image. Verify the input hash first. Use readable source names for free functions/data and unique linkage spellings for overloaded class members; if multiple entities share a spelling, retain a unique analysis suffix and record the canonical linkage separately.

Keep IDA comments as short as possible: no redundant names or addresses, UUID/provenance blocks or generic reconstruction disclaimers. Prefer no comment when the name or type already conveys the fact; keep only essential semantics, uncertainty or safety-relevant observed behavior. Preserve original and user comments. Record the previous IDA name, stable diffzilla UUID, original VA, canonical comparison linkage, evidence status and before/after history in an external sync receipt, not in IDB prose. Distinguish SDK/documented donor names from inferred reconstruction names and types. A rename must not silently settle unresolved qualifiers, signedness, return types, ownership or bounds. Correct misleading analyst labels when evidence supports the replacement.

Repair function boundaries or types only from verified instructions, callers and the reference audit. Inspect chunks and switch storage before changing an extent. Serialize mutations to the shared IDB, verify the changed entities and unchanged input identity afterward, save the database, and retain a scoped before/after record. IDA edits do not replace supported diffzilla transactions or independent export verification.

## Address comments and definition order

Immediately above every function definition and global/file-static variable definition, put the original image VA as an uppercase eight-digit comment, for example // 004023D0. This is a VA in the recorded image, not an RVA or rebuilt address. Never put it on a declaration: a header carries the address only where it holds the body or the data itself. Record the image hash in the name registry. Class members use offsets, not fabricated standalone addresses.

Use // ADDRESS_UNRESOLVED when correspondence is unknown. Use // NO_OUT_OF_LINE_COUNTERPART only for proved inline-only helpers, recording sites separately. Folded counterparts share the physical VA and record the folding relationship. Record generated initializer addresses beside the declaration that emits them; do not fabricate wrapper source for a comment.

Apply this convention to new/changed entities and finish the inventory during each module pass. Migrate existing unrelated source module by module. Keep longer experiments and name uncertainty in notes.

Keep recovered function definitions in the order of their original binary bodies: ascending original VA within each source module. Insert a new body at its proper position, not at the file end. Document folded or unresolved counterparts without inventing an address or reordering unrelated data or initializers.

## Own declarations and incomplete bodies

Include our owning header instead of repeating externs at call sites. Put an absent declaration and reconstruction stub in its actual owner module when established. Distinguish recovered ownership from provisional workbook grouping; a grouping guess is not canonical ownership.

Mark a stub incomplete with its signature, address, name evidence and owner record. Include explicitly marked stubs in ordinary builds so they can be filled in later. Keep original target functions in the completion denominator and assign zero progress while the provider is incomplete. Exclude placeholder/trap bodies as reconstruction providers; do not remove the target function from the inventory. Never present stub behavior as recovered behavior. A confirmed original no-op is a reconstruction, not an incomplete stub.

Do not invent a global definition while it might be an aggregate field, pooled storage or owned elsewhere. Keep the declaration in the module's single owning header and record the gap until the real object/owner is established. Use one header per module for function and data declarations; do not create separate _state headers.

## Shared bodies and duplicate source

One original physical body has one native identity and is counted once. Record all proved typed source counterparts and incoming operand identities. Do not duplicate original contributions for aliases.

A real shared helper has one source definition in its owner and a header. Independently meaningful constructors, destructors, overloads or methods folded by the linker keep their proper types/contracts. Identical bytes do not justify a variadic replacement. Record folding in the ledger and reproduce linker behavior when supported. A shared RET alone does not reveal original names or prove one variadic source declaration.

Checkpoint commits follow [core rules](../core.md#commits).
