# VC5 toolchain

The generic procedure for establishing a build profile and ABI is the [build-profile skill](../../skills/build-profile/SKILL.md). This page records
the VC5 components and how to run them in this workspace.

## Components

Seen on: VC5 (Dune 2000)

| Component (`toolkit/toolchains/<id>.toml`) | Versions |
| --- | --- |
| `vc5-rtm-compiler` | CL 11.00.7022 (C1XX.DLL and C2.EXE 11.00; C2 SHA-256 `6d1406af5f62647347cfa7175cd7e108b838d6841a546396f29252198a14d73d`), LINK 5.00.7022, NMAKE 1.62.7022 |
| `vc5-headers`, `vc5-crt` | VC5 SDK headers and runtime libraries/sources |
| `vc5-sp3-linker` | LINK 5.10.7303; links the US build of Dune 2000 1.02, the other versions use the RTM linker |

The game's `game.toml` lists the components it uses; a game can mix in other compilers (Dune builds its VQA modules with VC6; see the
[VC6 pack](../vc6/rules.md)). Each component manifest names its rules pack. `ws toolchain install GAME` installs the components into
`local/toolchains/` from hash-pinned packs or the user's own media.

## Required environment

- Run the preflight before legacy builds or inspections: `ws doctor GAME`, or `ws toolchain check GAME` for the toolchain alone.
- Invoke CL, LINK, LIB, DUMPBIN, NMAKE and related tools only through `ws run GAME TOOL …` or `run_tool` imported from `toolkit/vc5_environment.py`.
  `toolkit/vc5.ps1` and `toolkit/run-vc5.py` are the low-level launchers (`vc5.ps1 -Check` is the low-level preflight). Do not call SDK
  executables directly or construct a separate PATH/INCLUDE/LIB environment.
- Missing or mismatched DLLs must fail the preflight. Do not download DLLs, install system copies, or dismiss repeated loader dialogs as a build issue.
- Use the existing module builder and full audits, which share this environment (see [the matching gate](../../skills/matching-gate/SKILL.md)).
  Keep each build's object, PDB and output paths separate (`ws unit … --worker NAME`).
- The environment guide (commands and validation details) is
  [`toolkit/vc5/README.md`](https://github.com/OpenTS-Developers/Decomp_Toolkit/blob/main/vc5/README.md).

## VC5-specific build notes

- The installed CL 11.00.7022 is the VC5 candidate toolchain for Dune; it is not the C2 12.00.8966 backend researched by Crimson.
- Static layout checks must not cost front-end IDs in matching builds; see [ID numbering](id-numbering.md#limits).
