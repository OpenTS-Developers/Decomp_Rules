# VC6 compiler pack

Load this pack for Microsoft Visual C++ 6 modules in Tiberian Sun, Red Alert 2, Yuri's Revenge and Dune's VQA C++ code, together with the
[shared findings](../msvc-common/README.md).

See [native diagnostics](diagnostics.md) for controlled replay, inliner gates, optimizer context and limits on frame analysis.

Frames, control flow, types, inlining patterns and switches are in the shared findings, most of them seen on Tiberian Sun. The
[Crimson C2 research](../vc5/research/crimson-c2/README.md) is about VC6 12.00.8966; it is external and not reproduced here. This pack holds what is specific to VC6.

## Components

Versions read from the installed files.

| Source | Identity |
| --- | --- |
| Tiberian Sun notes | Game objects built with C2 12.00.8447; frozen VQA objects with C2 12.00.8168. Sun findings, not Dune defaults. |
| Installed `vc6-compiler` component (used by Dune for VQA) | CL 12.00.8168, C1/C1XX 12.00.8472, C2 12.00.8447, LINK 6.00.8447 (mixed service-pack file versions) |

Do not guess RTM or service-pack versions; split the component only when media evidence settles them. A finding that depends on a version says
so.

## Notes specific to VC6

- Legacy for-loop variable scope can leak a counter into the enclosing scope, depending on the active mode
  (see [control flow](../msvc-common/patterns-control-flow.md#local-scope-and-initialization)). Seen on: VC6 (Tiberian Sun).
- Record the target compiler's supported floating-point switches and settings. Do not infer them from a modern compiler's options.
- Sun's build settings are not defaults for another game ([build profile](../../skills/build-profile/SKILL.md#recover-the-effective-build)).
- Order of code and data inside an object: [layout.md](layout.md).
- VC6 inlines small `static` functions by itself: write a `.cpp` helper as `static`, not `inline`, wherever it fits. They can differ: a surviving
  `inline` copy goes to the end of the object. Seen on: VC6 (RA2, YR; ownrdraw.cpp).

## RTTI hierarchy attributes

Seen on: VC6 (Red Alert 2 and Tiberian Sun toolchain, standalone C++ probes). CL 12.00.8168, C1XX 12.00.8472, C2 12.00.8447,
with the game's Release flags including `/GR`. Read the attributes dword at `+4` of the 16-byte `??_R3` COFF record.

VC6 reuses ambiguous `??_R1` base class descriptors with the same linkage key across hierarchies in a translation unit. The probes agree
with a bit set when the hierarchy introduces an ambiguous base descriptor key. A hierarchy that reuses every ambiguous key gets `0x01`.
Both base arrays retain both ambiguous subobjects and their `0x02` base-descriptor flags. With one different base offset, both hierarchies
get `0x05` (`CHD_MULTINH | CHD_AMBIGUOUS`). In a three-diamond probe, a hierarchy can reuse its two keys from two different hierarchies.

```cpp
// Add "struct F;" here to exchange the two hierarchy attributes.
struct A { virtual void anchor(); };
struct B : A {};
struct C : A {};
struct D : B, C {};
struct F : B, C {};
F f;
D d;
```

Compile with `ws run GAME cl -- /nologo /c /GR probe.cpp` and the module's other flags. In this two-class probe `D` gets `0x05`
and `F` gets `0x01`. Adding the forward declaration gives `D` `0x01` and `F` `0x05`. Swapping the object definitions changes COFF
section order and preserves the flags. Removing `F f` gives `D` `0x05` even with the forward declaration or `typeid(F)` alone.
Distinct bases give `0x01`. A shared virtual base gives `0x03`. An inherited diamond can reuse keys even if the intermediate class's
`??_R3` is absent from COFF. Forward-declaring the derived class first reversed that result in the inherited-diamond probe.

Declaration order is not a general predictor. In the two-class probe, 125 or more unused enumerators placed before the class
definitions reverse the result with the hierarchies, their declarations and their uses in the same order; the threshold depends on
the enumerator name lengths, and the same count of unused macros has no effect. An enum after both classes has no effect. In an RA2
unit, one added inline overload in an unrelated header flipped `LocomotionClass` from `0x05` to `0x01`, and renaming three enumerators
flipped four other hierarchies. This points to compiler symbol-table state at class declaration time; the container and its order
remain unverified.

When a header edit flips this byte, compare the `??_R1` keys reached by competing hierarchies and the first declarations of their
classes, including forward declarations. Keep compiler path lengths fixed and compare owning objects. An include order or forward
declaration that restores the byte is a measured workaround, marked `FORCED`, and later unrelated declaration edits can undo it, so
check the linked `??_R3` attributes against the original after every full build.

## Inline expansion

Seen on: VC6 (standalone C++ probes). CL 12.00.8168, C1XX 12.00.8472, C2 12.00.8447, with `/Gr /MT /GR /Zi /Ot /Og /Oi /Oy /Ob2 /Gf`.

In a small caller, a plain leaf expanded with 12 updates of `x = (x * 33u) ^ p[i]`. At 13 it stayed outlined even with 240 caller updates.
Explicit `inline` moved the small-caller boundary to 75/76. With 80 caller updates, a 160-update explicit leaf expanded.
Under `/Ob1` the sampled plain leaves stayed outlined.

At nine repetitions, `if (p[i]) tick(x);` and `p[i] && tick(x);` produced identical 133-byte helper bodies. Only the latter expanded.
Caller spelling affected other sites too. With 24 guards and 16 five-update leaves, the `if` caller expanded 15 leaves and the `&&` caller expanded 12.

Each arithmetic leaf takes `unsigned x, volatile unsigned *p` and returns `x`. The caller ends with `x ^= p[80]` and returns it.
Let `S` count sequential explicit-inline sites, `P` caller updates before them and `N` updates per leaf. This fit predicts the sampled counts for `N >= 2`.

```text
available = max(1000, 50 + 24*S + 26*P)
cost      = 13*N + 17
expanded  = min(S, floor(available / cost))
```

All 1,296 calibration cases, 484 additional cases and 300 held-out callers agreed. The 75/76 boundary alone permits a floor of 992 to 1004 in these units.
A one-update leaf expanded at all 79 sites where the fit predicts 64. Adding 90 such sites raised the expansions among 60 eight-update leaves from 12 to 30.

Seen on: VC6 (native C2 12.00.8447, TS, RA2 and YR game flags, traced controls and a bounded cost experiment).
Use the [inline diagnostic](../../skills/vc6-inline/SKILL.md) when a helper call disagrees. The front end counts IL tuples.
For an ordinary eligible site the initial caller budget is twice the signed caller estimate, clamped to 1,000 through 35,000.
A cost up to 40 bypasses the remaining-budget test and consumes zero directly. The running size still increases.
For more expensive candidates subtract the cost on acceptance. Divide the balance by the remaining candidate count including this site
for nested expansion, truncating toward zero. Charge nested spending back to the parent. Other gates include depth, arguments and running size.
The one-update leaf costs 30. The 90 extra sites increase the budget without spending it, explaining 12 versus 30.
At a nested budget of 58, a cost of 58 expanded and 59 stayed outlined with the same body. This describes observed candidate checks.
It does not establish which calls enter the list, the historical source or the retail budget.

Earlier equal-cost statements expanded first. A costly surviving call could leave room for a later cheap expansion.
At paired arguments the right argument expanded first. Nested argument expressions expanded from the inside out.
Small wrapper chains reached eight levels. Larger wrappers stopped sooner. The general depth rule is unresolved.
Moving a definition below its caller with a forward declaration gave the same decisions in 72 paired callers.
Small later-defined helpers expanded with all four tested forms (plain, `inline`, `static` and `static inline`) in one translation unit.

Probe with `ws run GAME cl`, the module's flags and `/c /FA`. Give each site a distinct helper with observable inputs and consume its result.
Vary one expression, position, depth or body size at a time. Count calls and external tail jumps in the caller's listing and check the expanded operations.
An emitted helper body can coexist with an expanded call. Recheck the complete affected objects.
