# Analysis and source reconstruction

## Treat IDA as analysis evidence

Confirm the input image, architecture, hash, and database base before interpreting addresses. Query the connected MCP server's actual capabilities rather than assuming old tool names, port numbers, or plugin versions.

Use pseudocode to locate structure and disassembly to verify it. Check callers, callee bodies, read/write xrefs, raw data, and stack access. Use bounded queries for large functions. Keep a project-local record of reproducible decompiler hangs; Sun's hazardous addresses do not apply to another image. If decompilation fails, continue with bytes, disassembly, and control flow without pretending the missing output was checked.

Do not patch original bytes to improve a comparison. Preserve earlier analyst names/comments and explain conflicting interpretations. Names, enums, and types entered in IDA can bias later output; record their evidence rather than citing that output as independent confirmation.

## Recover types and signatures

Infer types from multiple uses, including stores and callers, not one load:

- A byte or word load can be a narrow member, an optimized wide value, or part of a packed object.
- A dword stack slot can hold a byte/word source value. Verify which bits consumers actually use.
- `movsx`, `movzx`, signed branches, logical/arithmetic shifts, and division corrections constrain signedness.
- An integer-looking immediate can be a float bit pattern. Decode the stored bytes and inspect neighboring uses.
- A value stored through `this + offset` belongs to the actual receiver or adjusted base subobject; verify inheritance, packing, padding, vtable layout, and sizeof.
- An absent return-value store suggests reviewing the signature. Trace every path and callers' uses: a prior call's return register may already contain the result. Unused results do not prove a function was void.
- Keep enum meanings separate from numeric coincidences. A resource ID and a window message with the same value do not establish the same meaning.
- A decompiler pointer type scales arithmetic. Pseudocode `p + 3` can represent a 12-byte increment for a four-byte pointee; inspect the machine increment before translating it.

For an unknown field, keep an offset-based name. For an unknown function/global, keep an address-based placeholder. Addresses identify an item only within the recorded image. A virtual placeholder should retain its slot identity.

Two independent signals are a useful minimum for a semantic rename: a string plus caller behavior, layout plus multiple accesses, or constants plus a callee contract. Two views derived from the same guessed IDA type are not independent evidence.

## Disabled helpers and uncertain prototypes

A folded/disabled RET erases argument use and most prototype evidence. Caller setup and stack cleanup establish the values/widths passed at those sites, not whether the original declaration was fixed-argument or variadic. Passing an unused zero is legal in a variadic call even without a format placeholder, but is not evidence of varargs.

Keep an established provisional interface and unknown parameter names while recording alternatives. Require independently identified source correspondence, argument-count/format evidence or a non-disabled body before promoting a printf-style prototype. A following no-argument call does not establish a flush role merely because it shares the RET. Preserve distinct call-site contracts and one physical identity.

## Recover source structure

A pseudocode variable can combine unrelated lifetimes sharing one register or stack home. It can also split a source value into several artificial variables. Recover logical identities from definitions, uses, aliasing, and paths.

Check these traps explicitly:

| Pseudocode shape | What to verify |
| --- | --- |
| Parameter reused as a local | Actual incoming and later stack-slot values |
| Commented `this = ...` or changed receiver register | A chain walk needs a local pointer and later accesses through the walked object |
| Multiple sequential conditions collapsed into if/else | Whether later tests still run after earlier work |
| Simplified sum or stride | Actual add/sub sequence, narrowing, and pointer units |
| Walking induction variables | Whether the compiler derived them from indexed expressions |
| Repeated calls collapsed into a cached value | Side effects and reads between calls |
| Label-heavy flow | Structured breaks/continues/returns, genuine shared cleanup, compiler tail merging |
| FP condition near an unrelated load | The comparison instruction and its actual x87 operands/status flags |

For x87 code, trace the FPU stack across `fld`, `fxch`, `fcom[p/pp]`, and `fnstsw`. A load between the compare and flag extraction is not necessarily the compared value. Preserve unordered/NaN handling where the branch permits it.

## Recover helpers and operators

Repeated arithmetic, tiny aggregate construction, fieldwise operator work, vtable accessors, wrapper calls, and array/count boilerplate suggest inline candidates. Search both headers and the same translation unit; automatic inlining need not use an `inline` keyword.

Compare candidate definitions, standalone bodies, and multiple sites. Zero xrefs can mean every call expanded, incomplete xrefs, dead retained code, or data references. It does not prove a function was absent or should be deleted.

Recover a helper boundary when interior calls remain out of line at a deeper inline level, or argument staging matches a wrapper's interface. Verify actual overloads: a derived object can silently bind to a base-type overload, and a missing include can make a 3D-looking operation use a 2D overload.

Keep target-specific conversions, direction constants, geometry types, RNG wrappers, timer layouts, and container APIs in project notes. Do not assume Sun's `*256 + 128`, angle scales, properties, or `Map[]` implementation exists in Dune.

Useful transferable clues include:

- Two component operations plus a copied third component can be a 2D overload acting on a 3D object.
- A fresh member copy passed by reference can be a value-returning accessor; passing the member directly avoids that temporary.
- A base-type operator result followed by a whole-object copy can be a derived conversion constructor.
- Calls interleaved with constructor stores can originate in member initializers. Initialization follows member declaration order, not the textual order of the initializer list.
- A wrapper whose discarded result vanishes may retain side-effecting interior calls.
- Static storage shared across translation units can belong to an external-linkage inline's local static. Verify COMDAT/linkage evidence before inventing file-local duplicates.
- A ring buffer's count/head/tail wrap and repeated initialization can be template methods and construction. Do not replace a target's const-cast implementation with cleaner semantics in a fidelity build.
- Literal zero can bind a pointer overload; verify that an element deletion and an index deletion are the intended calls.
- A packed mouse-coordinate copy with signed word reads can be `MAKEPOINTS`; shift-based extraction can have different temporary and access patterns.
- A byte splat followed by `rep stosd` and a continuing `rep stosb` tail can be one intrinsic `memset`. Preserve tail length and cursor compensation rather than reproducing two guessed calls.

A valid helper can be used differently at sibling sites. Do not invent numbered variants solely to steer the allocator. Direct arithmetic remains valid when the target evidence supports direct arithmetic; prefer established helpers when both explanations fit.

## Behavioral review

For image/codec/buffer routines, verify start pointers, each row/column advance, transparent or skipped spans, source consumption, masks, destination pitch, clipping, signed dimensions, and all exit paths. Distinguish scan cursors from saved fallback/result positions.

For object code, verify every call receiver, global versus `this` access, vtable slot, attached state, base offsets, and lifetime. A directly named method call can still act on the wrong object.

For stateful code, preserve read count and order. A macro can evaluate a timer or RNG more than once; an apparently equivalent cached value changes behavior.

Use known source releases as attributed references, then validate the target-specific behavior. Similar engine code does not establish identical bugs, types, constants, or module ownership.
