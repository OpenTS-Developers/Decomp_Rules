# Compiler patterns: stack frames and lifetimes

Each entry says which compiler it was seen on. On the other one it is untested: a place to start, not a fact. Use the original bytes, the target build
profile and a measured source experiment to decide each site. Other topics: [index](README.md).

## Stack frames and lifetimes

### Normalize stack addresses first

Holds for any compiler (x86 stack addressing).

Account for prologue saves, changing ESP at pushes/calls, dynamic argument space, hidden return pointers, and frame-pointer omission. EBP may be an ordinary register. Resolve a logical slot and its lifetime before treating different textual offsets as different fields.

### Reused parameter homes

Seen on: VC6 (Tiberian Sun)

A computed value stored in an incoming argument home can be a reassigned parameter, a spill, or a new local pooled into a dead home. Trace its definitions and later uses. Reassigning a genuine parameter rather than adding a local reproduced some Sun frames; the slot name alone does not prove that source spelling.

### Frame delta and object stride

Seen on: VC6 (Tiberian Sun)

Divide a frame delta by plausible aggregate sizes and locate their passed addresses. Regular spacing can distinguish a larger aggregate whose unused members leave no stores from a smaller reconstructed type. Include alignment, spills, and saved registers before concluding that an object is missing.

Identical instructions with a delta of one or more aggregate sizes suggest temporary pooling. A different call/inline decision can change whether address-passed locals need distinct homes. Resolve the call structure before adding locals.

### Named locals and unnamed temporaries

Seen on: VC6 (Tiberian Sun)

Calibrate the frame regions with a temporary identified independently, such as a visible call's hidden return buffer. Compiler temporaries were found at either end of different Sun frames; there is no universal high/low rule.

A returned aggregate passed directly as an argument and a named copy can have different homes and lifetimes. Small aggregates may share the apparent scalar region. Use type size, stores, copies, and call use together; frame position alone is insufficient.

### Temporary pooling and scope

Seen on: VC6 (Tiberian Sun)

A nested call-argument temporary can remain live through its enclosing expression. Hoisting a call or subscript into its own statement can release its slot sooner; nesting can retain it. Test both directions against the observed frame.

Block-scoped buffers and aggregates can overlap dead earlier locals. Widening scope can prevent that overlap. Declaration position within the same scope often did not steer it. The Sun notes also record disjoint byte scalars receiving separate homes where byte arrays could overlay; do not generalize that result to every type/build.

A constant store and an unrelated later use of the same slot can represent different source variables in disjoint scopes. Reconstruct the lifetimes rather than one implausible variable.

### Local names can steer `/Od` slot assignment

Seen on: VC5 (Dune 2000), `/Od`, one measured case (`volcheck.cpp`, VolumeCheck)

At `/Od`, VC5 assigned stack slots differently depending on local *names*, not just
declaration order and scope. Renaming a local from `file_count` to `dir_file_count` swapped two stack slots; matching also depended on the
locals' block scopes (Dune-2000 `821d7b3`). When an `/Od` body differs only by a slot permutation, try alternative plausible names and scopes
for the swapped locals before reordering declarations. This was not observed at `/O2`. One measured case, so the hashing or ordering
mechanism is unknown.

### Slot and encoding size

Holds for any compiler (x86 encoding).

A pure slot permutation can change code size without changing instruction count. Crossing the signed disp8 range requires disp32; short/near branches and immediate-width changes compound size deltas. An EBP-based SIB address can also need an extra displacement byte. Account for encodings and padding before searching for missing statements.

### First stores, types, and copies

Seen on: VC6 (Tiberian Sun)

Same-sized aggregate homes responded to first-store order in a recorded case, while simple declaration permutations often did nothing. Read statement order before trying arbitrary declarations.

A visible load/store of one slot can originate in a copy between two variables whose homes were coalesced. Literal self-assignment can fold away and fail to reproduce it. Check compatible live ranges and sibling source.

A named int holding `(int)fp_expression` and a double initialized from that same cast can use different conversion-temporary homes despite the same visible `__ftol`/store/`fild` sequence. Verify downstream conversions before changing the declared type.

### Aggregate construction and assignment

Seen on: VC6 (Tiberian Sun)

Adjacent fields stored from materialized constants/registers, reversed argument staging, or a second whole-object copy can distinguish constructor assignment from field assignment. Either shape can be correct at different sites.

A base-type operator result converted into a derived value can explain a temporary followed by a whole-object copy. An int-parameter constructor can compute at full width and narrow only at a word member store; a short local/cast can narrow earlier.

Eager stores before a guard can mean in-place assignment rather than a deferred `new_value` local. Read the exit path to determine whether it consumes the old or updated value.

A named source aggregate followed by a free multiply/operator can retain two sets of homes where construction plus an in-place compound operation coalesces them. Scalar operand width and selected overload can change x87 staging.

### Return buffers and RVO

Seen on: VC6 (Tiberian Sun)

Compare `return(T(...))` with returning a named local when the base constructs locally then copies into a hidden return buffer. Do not infer named source from that copy alone: truncating conversion arguments reproduced the same standalone body in the recorded point-operator counterexample.

Two source forms can emit identical standalone code but differ in inline cost. Check both the out-of-line function and callers before changing a shared return idiom.

### Destructor placement and generated code

Seen on: VC6 (Tiberian Sun) for the destructor shape. The lifetime rules are part of the language.

An unnamed temporary is destroyed at full-expression end; a named automatic object is destroyed at scope exit. Separate early returns, loop breaks, and backedges can carry distinct cleanup copies. Recover lifetimes before hand-writing destructor calls.

A derived scalar deleting destructor's vtable reset distinguished an explicitly declared empty destructor from an implicit destructor in one VC6 experiment. The absence of a separate ordinary destructor symbol proves neither case. Check base/member destruction, optimization, and related generated bodies before promoting that clue.

### Before and after calls

Seen on: VC6 (Tiberian Sun)

A value loaded before an opaque call and tested afterward can be a genuine snapshot. Re-reading the member afterward changes behavior if the call can modify it. Missing snapshots can free registers for constant webs and rotate the entire allocation.

Pure arithmetic in a named local can still sink across `operator new`; an opaque call or potentially aliased memory read can pin it. Compare argument staging before/after allocation and its null branch.

A direct new-expression passed by reference produced per-path temporary stores in a recorded case; assignment to a local produced one store at the join. Choose by the actual stores.

### Deferred register saves

Seen on: VC6 (Tiberian Sun)

Pushes deferred into straight-line code can simply be lazy saves at a register's first definition. Saves past an early-out can reflect a helper boundary, an induction-variable preheader, or other optimizer scheduling. The guarded two-phase prologue is a lead, not proof of an inlined helper. Verify the body and all epilogue pop sequences.
