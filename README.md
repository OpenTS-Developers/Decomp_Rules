# Decomp_Rules

How the OpenTS decompilations are done: rules for reconstructing 32-bit x86 C and C++ so that Microsoft Visual C++ 5 or 6 compiles it back into the original
machine code. They are written for the people and the AI agents who work on the games, and hold what several games share. What is true of one game only is in
that game's `AGENTS.md`.

## Where to start

Read [core.md](core.md) first. It applies to every task and says what else to read for the task at hand: naming, source conventions, data, comparison, the
compiler's behavior, or a step-by-step procedure from [`skills/`](skills/).

The rules are used inside [Decomp_Workspace](https://github.com/OpenTS-Developers/Decomp_Workspace), which provides the `ws` command and the `local/` folder that they mention.

## Where a finding was seen

VC5 and VC6 behave differently, so each compiler finding has a line that says where it was seen, for example `Seen on: VC6 (Tiberian Sun)`. On another
compiler it is a place to start, not a fact. The compiler findings are in [`compilers/`](compilers/): the shared ones in
[`msvc-common/`](compilers/msvc-common/README.md), the rest under their compiler. The `research/` folders hold supporting material, not rules.

## Contributing

Fork the repository and open a pull request against `main`. For a new compiler finding, name a function that shows it, with the compiler and
game. Facts about one game's own code belong in that game's repository. `ws doctor` checks the links and the size limits of the files.

## License

MIT; see [LICENSE](LICENSE).
