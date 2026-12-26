# Compiler patterns: inlining and residuals

Each entry says which compiler it was seen on. On the other one it is untested: a place to start, not a fact. Use the original bytes, the target build
profile and a measured source experiment to decide each site. Other topics: [index](README.md).

## Inlining

### Restore the helper tree

Seen on: VC6 (Tiberian Sun)

Hand-expanding a helper moves its interior candidates to a shallower level and can change its calls, frame, and allocation throughout a caller. Restore the supported wrapper/helper/operator structure before tuning individual sites.

Out-parameters, loops, virtual calls, and a large-looking body do not by themselves rule out automatic inlining. A discarded result can remove tests while retaining side-effecting calls.

### A matching standalone body is insufficient

Seen on: VC6 (Tiberian Sun)

A callee can be byte-exact out of line while its pre-optimization source structure gives a different inline cost. Named references, unused result captures, conversions, and constructor forwarding can matter despite identical optimized standalone bytes. Check the caller and callee together.

A retained out-of-line body does not prove there were call xrefs. External linkage can require emission while every in-unit call expands. Static versus external linkage and COMDAT behavior require object/link evidence; zero xrefs alone cannot decide them.

### Budget of an `inline` callee

Seen on: VC5 (Dune 2000) (blit family in image.cpp; read in C2 at 0x40F391 and 0x410F51)

The budget of a caller is max(1000, 2 × its own cost), capped at 35000. An `inline` callee that costs more than 40 and more than what is left stays a
call. The cost is the 16-bit word that C1XX writes in the callee's GL record. A plain `static` helper of that size is not expanded: it needs
`static inline`. A null test on the address of a local (`if (from)` with `from = &rect`) is the trace of a parameter of an inlined function.

### Cost, depth, and source order

Seen on: VC6 (Tiberian Sun)

The VC6 notes record caller-size and nested-depth effects, with tiny candidates remaining out of line in large callers. Pre-elimination constructs could move the estimate: adding or removing a dead capture/empty conditional, or an explicit aggregate conversion, changed later decisions.

The response was not monotonic. A later identical site could expand after an earlier refusal, and more weight could reverse a previous decision. Ordering alone does not prove manual expansion. Some local differences resisted substantial weight probes; do not diagnose every refusal as missing weight.

Do not add artificial ballast. Reconstruct a supported original statement, capture, or conversion and verify the affected caller set.

### Forwarding constructors and forceinline

Seen on: VC6 (Tiberian Sun)

A forwarding constructor sometimes collapsed without consuming an apparent depth level; another case matched only when the temporary used the base type directly. Consider the hierarchy and copy constructor before blaming argument staging on compiler versions.

Outer `__forceinline` versus inner `__forceinline`, and a static helper versus a member helper, changed nested decisions in recorded VC6 experiments. Some results introduced return staging differences. This is a toolchain-specific last resort, not a guarantee or a VC5 default; confirm keyword support and inspect every affected copy.

### Targeted pragmas

Seen on: VC6 (Tiberian Sun) for the effects. Microsoft documents the placement.

Prefer recovered source structure and build settings. When the original demonstrably emits one isolated call, a narrow directive can be a documented stopgap.

```cpp
#pragma auto_inline(off)
void Helper(/* actual parameters */)
{
    /* reconstructed body */
}
#pragma auto_inline(on)
```

Place `auto_inline` around the definition, not inside its body; it removes that definition from automatic candidate selection. [Microsoft's pragma reference](https://learn.microsoft.com/en-us/cpp/preprocessor/auto-inline?view=msvc-170) documents that placement. Keep the original directive state in mind rather than blindly enabling a previously disabled region.

```cpp
#pragma inline_depth(0)
    Helper(/* actual arguments */);
#pragma inline_depth()
```

Recorded VC6 tests used the call-site form to inhibit expansion; restoring the default is appropriate only when the prior state was the default. It can catch other calls in the expression and change decisions elsewhere. Depth 1/2 had no effect at several tested Sun sites; this does not prove they are universally ignored.

A directive before a closing brace can affect implicit destructors. It can also force a whole destructor out of line where the base expanded its shell and called only its interior cleanup. Do not accept that as an exact reconstruction.

A declaration in a small directive-controlled block can isolate a constructor while leaving assignment/destruction outside the directive; verify lifetime and all generated calls. Recheck caller neighbors after every directive experiment. The general search-depth contract and forceinline exception are documented by [Microsoft](https://learn.microsoft.com/en-us/cpp/preprocessor/inline-depth?view=msvc-170); legacy behavior must be measured.

### Translation-unit and header effects

Seen on: VC6 (Tiberian Sun); the header-type effect on VC5 (Dune 2000)

Enum-member deletions, declaration `()` versus `(void)`, inline member sets, and definition packaging perturbed scheduling in recorded Sun experiments, including functions that never used the edited entity. A rename can instead break reference pairing without changing code.

In Dune, replacing the otherwise unused `struct TRect` and `struct TPathPoint` declarations with Windows
`RECT`/`POINT` changed register choice and load order in seven functions of TUs (ai, map, world, unit, image, particle) that use neither
type. Re-adding the dead structs restored most of them. Treat such losses as floating residuals of a correct type change; do not keep
dead declarations to preserve them.

Use control rebuilds and include-closure bisection before attribution. Additions/renames were neutral in particular experiments, not guaranteed neutral globally. Do not change a shared header to fix one call site without checking its dependent units.

## Residuals and failed experiments

Seen on: VC6 (Tiberian Sun). For the VC5 mechanisms see [ID numbering](../vc5/id-numbering.md).

Record persistent unresolved shapes rather than declaring them compiler defects:

- Kept dominated tests or self-stores: inspect address exposure, aliasing, flags, and missing source structure.
- Identity followed by transform: inspect constant propagation through integer stores and float reads.
- By-value argument staging or entry parameter caching: inspect hierarchy, copies, call boundaries, and pressure.
- Register-held switch results versus reloaded homes: compare path values before reporting a return bug.
- Cross-switch merge survivor or mid-function join placement: recover dispatch and source case set, then time-box layout experiments.
- Canonicalized masks, products, and isolated register copies: check source type, live ranges, and already tested local forms.

Commonly neutral in recorded contexts were declaration-only permutations, loop-counter scope respelling, elementary commutative swaps, and alternate cast tokens. They remain possible probes only when new target evidence makes them relevant.

Do not repeat a refuted family-wide constructor rewrite or blanket inline suppression without new evidence.
A directive can fix a local call shape while rotating the whole frame. Check for a source form that preserves both.

Parked means the matching spelling is unresolved. Preserve the verified behavior, current measurements, and tried forms so a new compiler finding can reopen it.
