---
name: build-profile
description: Load when establishing a module's compiler components, flags or calling convention, or setting up or debugging a legacy build.
---

# Toolchain and build

## Identify components per module

VC5 and VC6 are separate profiles. Service packs, mixed compiler installations, and prebuilt libraries can produce different code. Record versions and hashes of the compiler driver, C/C++ front ends, optimizer back end, assembler, linker, SDK headers, and relevant runtime/static libraries.

PE Rich records and COFF `@comp.id` stamps can support back-end identification when present. They do not prove the original front-end build, all flags, or every module's provenance. Keep unknowns explicit.

Known component identities are recorded per compiler pack ([VC5](../../compilers/vc5/toolchain.md), [VC6](../../compilers/vc6/rules.md)); they are not defaults for another game.

Establish a control rebuild before attributing a small difference to an edit. The inherited notes record data emission reordering, occasional instruction scheduling differences, and RTTI differences across unchanged-source builds. Do not assume a whole-object hash or one reloc-masked function comparison is perfectly deterministic.

## Recover the effective build

Use the project's active configuration and source list. In a Developer Studio project, inspect configuration blocks, `# ADD`, `# SUBTRACT`, per-file overrides, exclusions, custom steps, and workspace/library dependencies. The checked-in starter is evidence of its current build; it is not proof of the shipped executable's settings.

Capture the effective commands and include order. Keep compiler flag spelling and case intact.

| Setting | Why it matters |
| --- | --- |
| Optimization and inlining | Calls, instruction selection, strength reduction, function size |
| Calling convention | Registers, stack cleanup, decorated names |
| Packing, signed char, enum/member types | Field offsets, object size, loads, promotions |
| RTTI and exceptions | Generated metadata, cleanup paths, destructor structure |
| Runtime library and SDK | Helper implementations, imports, declarations, overloads |
| Intrinsics and string/function pooling | Calls, emitted data, section organization |
| Floating point options | Reassociation, spills, conversions, constant folding |
| Debug information and PCH | Build state, dependencies, reproducibility |
| Link ordering and linker options | Layout, COMDAT selection, imports, padding, sections |

`/Gr` selects fastcall defaults for eligible x86 functions; `/GR` enables RTTI. They are different options. Microsoft documents them separately: [calling convention switches](https://learn.microsoft.com/en-us/cpp/build/reference/gd-gr-gv-gz-calling-convention?view=msvc-170) and [RTTI](https://learn.microsoft.com/en-us/cpp/build/reference/gr-enable-run-time-type-information?view=msvc-170). Use documentation or help for the installed legacy tools when checking historical defaults.

Do not transfer Sun's linker defaults, section names, `/Gr`, `/MT`, packing, or optimization bundle without target evidence. A convenience build with a modern compiler can assist development; it does not validate legacy matching.

Optimization state can also change inside source through pragmas. Test command-line /Od and a local optimize-off region separately with the target compiler: an optimization bundle can leave intrinsics, string pooling or function packaging active despite the pragma. Identical function bytes/scores do not prove equivalent data/linkage or object layout. Check legacy option diagnostics rather than assuming modern negative spellings are accepted.

## Confirm the x86 ABI at callers and callees

| Candidate convention | Evidence to inspect |
| --- | --- |
| `__cdecl` | Stack arguments and caller cleanup; variadic calls |
| `__stdcall` | Stack arguments and callee cleanup |
| `__fastcall` | Eligible arguments in ECX/EDX; remaining arguments and callee cleanup |
| `__thiscall` | ECX receiver; stack arguments and callee cleanup for ordinary fixed-argument members |

Decorated names corroborate signatures, but analyst-assigned names can be wrong. Verify argument widths, reference versus value passing, hidden aggregate return buffers, and how callers consume results. Small integer arguments may occupy a dword stack slot without having a dword source type. Destructors and thunks can have generated parameters or receiver adjustments.

The general x86 conventions are documented in [Microsoft's argument-passing reference](https://learn.microsoft.com/en-us/cpp/cpp/argument-passing-and-naming-conventions?view=msvc-170). Exact class/aggregate return rules must be checked against the legacy compiler and the target call sites.

Right-to-left stack placement does not make all C++ expression evaluation order a language guarantee. Observe actual call and constructor evaluation order, especially RNG and side-effecting getters.

## Build reliably

Use the original include/library environment, not a machine-global modern SDK or STL configuration. When the workspace supplies a checked toolchain launcher, use it for compiler, linker, librarian and inspection commands. Every build shares that launcher instead of constructing its own environment. Preflight both imported and dynamically loaded legacy DLLs; report a missing/mismatched component before starting the tool. Scope dependency installation and environment changes to the private toolchain. Editor diagnostics can reject valid legacy extensions or accept constructs the legacy compiler rejects. The target compiler is the dialect check.

Single-file builds are useful for iteration. Give concurrent compiles separate object outputs and PDB paths; isolate repeated builds of the same file in separate directories. Do not assume modern `/FS` behavior exists in VC5/VC6.

Respect project exclusions and included implementation files. Do not compile an excluded generated file twice or skip an input merely because it looks redundant. Rebuild the include/dependency closure after a shared change, and link when the task affects declarations or dependencies.

Keep generated objects, logs, harness outputs, and exports outside canonical mapping metadata. Record configuration and output paths so comparison tools read the new object.

## Compiler probes

When a compiler pattern remains ambiguous, compile a small source pair with the target flags and inspect its assembly listing and COFF sections. Change one feature at a time. Match the original's ABI and relevant source context; an isolated successful probe is evidence for a mechanism, not proof of the original spelling.
