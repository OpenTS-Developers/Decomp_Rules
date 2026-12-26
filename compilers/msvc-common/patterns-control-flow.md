# Compiler patterns: control flow and loops

Each entry says which compiler it was seen on. On the other one it is untested: a place to start, not a fact. Use the original bytes, the target build
profile and a measured source experiment to decide each site. Other topics: [index](README.md).

## Control flow and loops

### Local scope and initialization

Seen on: VC6 (Tiberian Sun) for the for-scope leak. The label and initialization rule is part of the language.

VC6's legacy for-variable scope can leak a counter into the enclosing scope, depending on the active mode. Repeated declarations that a modern compiler accepts can therefore conflict. Check the actual compiler/settings and use the original scoped or reused counter shape.

A goto or switch label cannot bypass an initialized automatic declaration where the language/compiler prohibits it. For a genuine shared body, put declarations in a valid enclosing scope and assign on the appropriate paths; preserve lifetime and destruction.

### Caller stack cleanup

Seen on: VC6 (Tiberian Sun)

Adjacent cdecl calls can share one later stack adjustment. Determine argument counts and cleanup from the whole call sequence, including pushes and surviving temporaries, rather than assigning one nearby add-ESP to one call.

### Comparison flags shared by tests

Seen on: VC6 (Tiberian Sun)

A single `cmp` can feed both an ordering branch and an equality branch. A rotated `while (x != K)` with an interior `if (x < K)` reproduced one such pattern without a carried bool or duplicate lookup. Check that intervening instructions preserve flags.

A `cmp reg, reg` can be a repeated source comparison on a path where a prior test established equality. Keep the repeated condition when the binary demonstrates it; do not add a self-compare mechanically.

### One top test versus rotated tests

Seen on: VC6 (Tiberian Sun)

A single top bound test and a bare equality latch can come from `while (true)` with break tests. A conventional bounded while may rotate and duplicate the bound. Recover which edge enters the test and which re-enters the body.

A dominating guard plus a for-loop sometimes retained two entry tests under VC6. A guarded do-while or bare for reproduced a single test. Match zero-trip behavior and whether counter initialization occurs before or after the guard.

### Calls inside loop conditions

Seen on: VC6 (Tiberian Sun)

For `while ((count++ < limit) && Get(...))`, a constant initial comparison can disappear and the latch can thread back into the call. A do-while with a top break can instead duplicate the call test. Preserve pre/post-increment semantics and the continue destination.

### Continue and exhaustion paths

Seen on: VC6 (Tiberian Sun)

A duplicated pointer advance on a skip path can correspond to `p = p->next; continue;`. Moving it to one shared latch can change layout and behavior around later work.

Found and exhausted exits taking different paths without a post-loop retest can mean the exhaustion handler lives inside an infinite scan loop. Preserve a saved fallback/result independently of a scan cursor; a backward scan can legitimately reach zero while its fallback retains an earlier position.

### Retry within iteration

Seen on: VC6 (Tiberian Sun)

A no-progress edge returning directly to the body, with one predecessor for increment/bound work, can be an inner do-while inside an outer loop. Test that shape before flattening it to `if (progress) ++i` in a single while.

### Indexed expressions and induction variables

Seen on: VC6 (Tiberian Sun)

Constant-step walkers in pseudocode can be compiler strength reduction of `base[i * stride]` or `(i + 1) * step`. Frame inventory, guard placement, and sibling expressions can expose invented source accumulators. A preheader initialization or latch order can change when an explicit walker is replaced by its counter expression.

Conversely, named walkers with member compound assignments matched a recorded case where an expression form was merged into the walker initialization. Use both possibilities as hypotheses; an `add reg, K` alone cannot distinguish them.

### Signed pointer end tests come from index loops

Seen on: VC5 (Dune 2000), `/O2` (`setup.cpp`, ReadSmokeData)

A pointer walk over a global array whose end test is a *signed* compare (`cmp reg, arr+N*size;
jl`) came from an `int` index loop, `for (int i = 0; i < N; ++i) f(arr[i]);`. VC5 strength-reduces the index to a pointer but keeps the
index's signed condition. A plain pointer compare gives `jb`. About 35 loops in eight functions compiled byte-identically with the index form in place of
`(int)p < (int)(arr + N)` casts. Reach for the index loop before writing signed pointer casts. An unsigned end test (`jb`) matches an `unsigned int`
index loop the same way (ReadSmokeData). Prefer that over an explicit pointer walk. LoadMouse uses nested bank and frame indices
for its 33 × 8 images. The bitmap loop uses `frame * 48` and `bank * 48` for the coordinates.

### Multiply versus a named shift

Seen on: VC6 (Tiberian Sun)

In a recorded VC6 loop, `y * 256` was strength-reduced even through a local, while a named `row = y << 8` kept an in-body shift. Repeating an inline shift at every use produced a hybrid. Treat this as a context-specific probe when the base shows an in-body shift and a simple counter latch.

### Container preheaders and aliasing

Seen on: VC6 (Tiberian Sun)

Count loaded before a guard and storage loaded after it can indicate a pointer established inside an explicit nonempty guard. A predeclared pointer, indexed traversal, and guarded countdown walk can have different loads and latches.

Writes that may alias a container count or row-pointer array can block hoisting and reduction. A local copy of `table[row]` can permit a one-time row load and pointer walk. Cache only if original behavior supports it.

Two parallel same-stride walkers biased to different members can reflect two syntactic access families, such as raw storage and a container subscript. They are not proof of two explicit pointer variables.

### Direct field counters

Seen on: VC6 (Tiberian Sun)

A field used as the induction variable can preserve entry/exit stores while the compiler promotes its current value into a register. A scalar counter plus final field assignment can remove those stores and change register pressure. Check whether memset supplied the only initialization before adding an explicit zero store.

### Branch polarity and cold arms

Seen on: VC6 (Tiberian Sun)

Physical body order helps test the source's condition orientation, but inlining and cold-block placement can invert the simple then/else expectation. Recover the actual edge destinations and compare natural source forms.

A ternary with a call arm and a constant arm placed the constant arm after the epilogue in a recorded case. An explicit if/else kept it near the join. Per-arm constant spills and backward jumps can also reflect an inlined helper's early returns.

### Calls, tails, and epilogues

Seen on: VC6 (Tiberian Sun)

Per-arm argument pushes around one shared call can be separate source calls that the compiler tail-merged, rather than one call with a ternary argument.

Repeated machine tails can arise from duplicated source, implicit destructors, or optimizer duplication. Shared machine tails can arise from separate source calls or explicit shared cleanup. Check return/break behavior and cleanup count before choosing one source body.

Labels can affect whether shared tails merge or move out of line. A tiny switch and a nested if/else can share dispatch instructions while retaining different tail copies. This is a codegen observation, not a reason to write `goto`: reach shared tails through ordinary control flow first, and keep a `goto` only when it matches retail and the measured structured forms do not ([core style](../../core.md#style-and-documentation)).

### Repeated evaluation in clamps

Seen on: VC6 (Tiberian Sun) for the generated code. Macro versus function evaluation is part of the language.

Inspect the actual definitions of clamp macros and functions. A ternary/macro can recompute a selected operand, while a function evaluates the argument once. Case in a helper's name is not enough to identify which form it is.

When a timer/getter is read before a guard, during a clamp comparison, and again in the selected arm, preserve all three reads and their order. An explicit if/else completed before subsequent setup can differ from a clamp nested in a later call argument. Avoid introducing a cached value or extra evaluation.

### Kept redundant operations

Seen on: VC6 (Tiberian Sun)

Repeated calls, redundant masks/tests, and cancelling field updates can be authentic. Removing a repeated use can change whether a value stays in a register. Missing compared/store operations can also be decompiler simplification.

Adjacent redundant negations often folded, while a pair interleaved with another member update survived in a recorded case. Compound masks sometimes survived where equivalent expression masks folded. Reconstruct plausible statements; do not force dead operations with arbitrary volatile or opaque data.

### Bottom-tested loops with a provably true first test

Seen on: VC5 (Dune 2000)

VC5 emits a bottom-tested loop for `int i = 0; while (i < 10) { ... }` because it knows the first test passes. A `do`/`while` shape in the listing
is therefore not evidence of a source `do`/`while`. Try the natural `for`/`while` spelling and keep it if the checked build is byte-identical
(see [loop form](../../core/source-conventions.md#spelling)). Countdown `dec`/`jne` walks still need listing proof before
converting them to a counted `for`.
