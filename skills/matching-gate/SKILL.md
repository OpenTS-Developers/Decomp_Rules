---
name: matching-gate
description: Load when running a full build and score gate for a game (after a batch, a migration step or a shared-header change) or a worker unit build.
---

# Build and score gate

Commands use the workspace `ws` CLI (`ws.cmd` / `toolkit/ws.py`). Games come from `workspace.toml` and each game's `game.toml`. All outputs use
fixed paths under `local/` (resolved by `toolkit/ws_paths.py`); nothing tracked refers to a hash- or date-named folder. Examples use `dune2000`.

## Setup and health

- `ws doctor [GAME]` checks the workspace, toolchains, originals and instruction files.
- `ws toolchain install GAME` installs the game's hash-pinned components into `local/toolchains/` (default source `local/packs/<id>.zip`, fetched from the `[packs]` release if missing;
  `--from` accepts a directory, zip, 7z or disc image). `ws toolchain verify` re-checks the hashes.
- `ws originals install GAME` installs the original binaries into `local/originals/GAME/` (same pack fetch).

## Full gate

1. Build: `ws build GAME [LABEL]` writes the canonical build to `local/build/GAME/` (`native/` plus the `BUILD.json` stamp). Builds are
   incremental: an object is rebuilt when its command changed or its source or a header it read is newer (`native/deps.json`);
   `--full` rebuilds everything. A gate after compiler-flag or toolchain changes uses `--full`.
2. Score: `ws compare dune2000 [--baseline NAME]` runs `diffzilla diff` over every unit and compares rows exactly with a saved baseline
   (for example `--baseline before`). `--save-baseline NAME` stores the current scores. When the MCP host holds the project lock, `ws compare`
   measures a lock-free copy of the project files; the digest is content-based, so the result is the same.
3. `ws ref dune2000` refreshes `local/ref/dune2000/` and its manifest. For an unfolded MCP export, use `ws ref dune2000 --from DIR`.
   This moves the package directory. Supply a copy if you need to keep the original.
4. Audits: `ws audit dune2000 KIND` (build, data-regions, link-inputs, source-order). Function and data order: diffzilla's linked comparison.
5. Compare normalized digests with `python -B toolkit/normalized_objects.py A B` for object directories A and B.
   Timestamps and debug paths can change raw bytes between builds.

`diffzilla diff` (through `ws compare`) is the measurement.

Keep the gate mechanical: reuse verified evidence, run one fresh combined build and the score/audits, and investigate only a concrete
integration failure. Park an affected module with explicit incomplete coverage rather than hold unrelated verified work.

## Worker builds

- `ws unit GAME MODULE --worker NAME` builds one module (e.g. `code/memory`) into `local/workers/GAME/NAME/`. One run per name at a time.
- `ws unit GAME MODULE --into-build [--link]` compiles the module into the canonical build instead, where diffzilla's project reads
  objects (its **Build one object** command runs this). `BUILD.json` then lists the module under `rebuilt_since`. Builds into one folder are
  serialized by a lock.
- For a worker build, `--compare` runs `diffzilla diff --unit` against a private project copy and writes the worker's `scores.json`.
  The default worker is `unit`. Use `--into-build --compare` to build and score the canonical object.
  `ws compare GAME --unit MODULE` scores it without rebuilding.
- Give each concurrent build its own worker name, so objects, PDBs and outputs stay separate; compiler processes may run concurrently.
  Worker builds must not publish the reference selector.
- Run legacy tools through `ws run GAME TOOL …`, which builds PATH/INCLUDE/LIB from the game's components and runs the preflight.

## Pitfalls

- `toolkit/vc5.ps1 -Check` hangs under Git Bash when the PowerShell profile loads; use `powershell -NoProfile`.
- Executables written by a sandboxed session get "C1083 Permission denied" on `%TEMP%` (an inherited ACE). `ws run` and the build tools default
  `TEMP` to `local/tmp/<name>`. Do not change ACLs.
