# Tiberian Sun line

Red Alert 2 forked from Tiberian Sun, and Yuri's Revenge from Red Alert 2. Each reconstruction has its own repository.
Apply shared changes in each affected checkout. All three follow [core](../../core.md) and [source conventions](../../core/source-conventions.md).

## Names

- Precedence: Tiberian Sun names, then reviewed names, then coined names. A Tiberian Sun placeholder (`EV_11`, `RMODE_4`, `field_XX`) is not a
  winning name: an evidence-based Red Alert 2 or Yuri's Revenge name for the same slot wins, and Tiberian Sun takes it too.
- A name for anything present in more than one of the three games changes in all of them in the same change, in source and project symbol
  names. Before naming a slot in one game, reuse the name another game already gives it.
- Bool members are `Is<Name>` or `Has<Name>`; an INI-backed bool takes its key after the prefix (`FlyBy` becomes `IsFlyBy`). Tiberian Sun's own
  bare names (`Bases`, `CanDraw`) and members of a family that already uses them are the exceptions.
- Approved module names stay as approved, long names included (Red Alert 2's own `__FILE__` strings are long). Only `audio/` uses 8.3 names.

## One tree, three games

- Keep the three games' source alike. Every divergence needs a probable cause. When one game needs a source shape and the others are indifferent,
  all three use it. Keep a different shape only where measured differences in the changed code require it.
- Code that a later game removed may be deleted or disabled with the file's `NEVER`/`OBSOLETE` spelling, by judgment. Firestorm-only code is
  normally deleted; whole modules that a later game lacks are deleted from it.
- Red Alert 2 inserted virtuals in the middle of inherited vtables. Pair Tiberian Sun and Red Alert 2 tables through proven anchors, never by slot
  index.
- Some Tiberian Sun runtime globals are compile-time constants in Red Alert 2 (`ISO_TILE_PIXEL_W/H`). Decide per global from the exe: an
  initializer and memory loads mean data, immediates everywhere mean a constant. Fix it in the shared header.
- Cell size changed from 48x24 to 60x30. A number that Red Alert 2 scaled uses the macro (`CELL_PIXEL_*` where Tiberian Sun had an immediate,
  `ISO_TILE_PIXEL_*` where it read the runtime global) in both games. A number Red Alert 2 kept is written as the literal with
  `// Should be <expr>.` in both games.

## Spelling

- Out-of-class function bodies are never one-liners; one-line bodies are for in-class definitions in headers. `class` and `namespace` put the
  opening brace on its own line; `struct` may keep it on the declaration line. Group code with blank lines in the Westwood way (after declarations,
  around loops and multi-line ifs, between logical steps), but none directly before a closing `}`. Where the context is the usual Tiberian Sun
  style, write `return(x);` and braced bodies on their own lines.
- `false`/`true` and `NULL`, never `0`/`1`/`0`, judged by the real type (`BOOL` and int flags are not bool). The exception is a line that exists
  with that spelling in released Westwood source.
- `int` where Tiberian Sun has `int`, unless `long` changes the code. Never change a type to fit a project name's mangling; rename the project
  symbol to the `int` linkage instead.
- Enumerators take an explicit value only where it is needed: a gap, a jump, a `0` or `-1` anchor, an alias. Lines inherited from Tiberian Sun or
  Westwood source keep their spelling.
- UI text: every fixed `TXT_` label is fetched with `Fetch_String(TXT_X)`; `UITextFetch(label)` is for other or variable labels. UI text is typed
  `uitext` and literals are `UITEXT("...")`; API wide strings stay `wchar_t`. The typedef, the macro and the `UITextMgr` API live in one `uitext.h`.
  A text fetch whose retail line number repeats across sites goes through one helper; call it at every site.

## Header constants and RTTI

- Header constants are restored in their headers, and each one's per-unit copies must equal retail exactly: no extra copies, none missing, in
  the retail position and initializer order. Fix differences in the include structure (moving declarations between headers is expected), never
  with per-unit `#ifdef`s or deletions.
- Do not chase RTTI hierarchy-attribute flips until they are among the last differences: write the natural source, run the RTTI checks for
  information and list the flips. They do not block a merge.

## Address comments

Keep each inherited `// TS:` address line. A verified counterpart in a later game gets its own `// RA2: 0x00AABBCC` or `// YR: 0x00AABBCC` line
beside it.
