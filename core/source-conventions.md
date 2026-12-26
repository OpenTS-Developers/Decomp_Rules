# Source conventions

These rules shape the recovered source in every game. The game profile and its line pack (for example [the Tiberian Sun line](../lines/ts/rules.md))
add or narrow them; where a game's own style guide differs on spelling, the game's guide wins.

## Aim

Write source that reads as real code: systematic, consistent and natural. Use one spelling per operation, consistent member families and natural
conversions. An odd cast, inline or statement form appears only where the binary proves it. When a match seems to need one, first look for an earlier
change of ours (a wrong type, size or helper) that caused it and fix that instead.

## Forced forms and hacks

- A form kept only because it matches, where the natural form is known, carries `// FORCED: <natural form>` on the line before. The note shows the
  natural code itself, not a description of it; a helper that exists only to force a match carries the note on its own line. Keep it local to the
  function or unit, never in a shared header for one caller. Unmarked forcing is a review finding; a later pass removes forced forms.
- A small function with its own address inside its module's range was written in the `.cpp`. That is its natural form, so it gets no `FORCED` note.
- Do not add declarations, enumerators or statements just for their count. Follow the game profile for evidenced discarded declarations that affect IDs.
  Do not use off-retail `#line` or choose string or literal order to steer registers or scheduling. Report the drift.
- No section pragmas (`bss_seg`, `data_seg`, `const_seg`, `$`-suffixed sections) to force data order. Accept the order drop; data order is its own
  pass.
- No offset or vtable casts in game code (`(char *)p + 0x294`, `(*(F **)p)[n]`); buffers and wire packets are the exception. A body that needs a
  member or virtual that is not declared yet stays a stub until the declaration exists.
- Restored declarations and header constants go into headers that already exist. Do not add a header only to steer include chains, per-unit copies
  or RTTI; report the misfit instead.
- No locals of our own to chase a count. A named local or held condition that the code genuinely uses is real source and stays.

## Spelling

- New and changed lines take the style of their file and neighbouring lines: if the context writes one-line `if (c) stmt;`, write the same.
  Do not restyle unrelated lines.
- Keep a number in the base its context uses. Hexadecimal is for flags, masks, addresses and bit patterns, or where the context is already hex.
  A value that a later game changed keeps the base of the value it replaces.
- Loop form: prefer `for (init; cond; step)` over an equivalent `while`; do not write a `for` with an empty init (give it the init or use `while`).
  Prefer `while`/`for` over `do`/`while` when the first test is provably true and the checked build is byte-identical; keep `do`/`while` only where
  the body really runs before the first test.
- Commented-out code from the original source stays, without the inline comment on that line. This also holds where a game's profile strips the
  original prose comments.
- Add `const` where a Westwood ancestor or retail evidence shows it, and rename the project linkage with it. A general const pass comes later.

## Enums

- Values belong to their enum at their real positions. No local typed constants, literal casts (`(MouseType)38`) or `#define` aliases to reach a
  value the enum lacks. A value with no evidenced name gets a stub name (`MOUSE_66`), never a name guessed from art or frame numbers.
- Write an enumerator's value only where it is needed: a gap, a jump, an alias, or a 0 or -1 anchor. A run of values that equal the implicit ones is
  written without them. Never strip a value from a line inherited from released original source.
- A field, parameter or local with a closed set of values (state machines, modes, phases, result codes) gets an enum at class, function or file
  scope, even when no original name survives. Values come from retail; the names are provisional and go to review.
- An enum parsed by name from a string table takes enumerator names derivable from the strings, in table order. A mistake in a retail table keeps
  the retail data, with a `// Wrong: ...` note on the affected lines.

## Names

[Names and source ownership](names-and-source.md) defines name evidence. In addition:

- An unnamed function keeps a stub (`Class::func_004A1B20`, or `sub_004A1B20` while the class is unproven). Working names that only look finished
  (`No_Op`, `Nullsub`, `Get_Some_X`, `Unknown`) are not applied.
- A name needs evidence: a read or write that shows purpose, an INI key, an exe string, an assert, RTTI, or a counterpart in an ancestor game.
  A field with such evidence takes that name and is never a stub. An unknown field stays `field_<offset>`; do not turn it into a plausible word
  (`Reserved`, `State`, `Unused`, `Transient`). Check compiler padding against the retail offsets and stride before keeping a gap as a member.
- A file-level variable that nothing references, with no name evidence, is `Unused<Module><Type>[N]` (`UnusedWonlineDouble1`); do not guess a purpose.
- Name a virtual only together with every override of its slot. Look at what a function does and how its callers use the result. Name a system
  (a group of functions with their own fields and globals) in one pass. Settle the signature before the name, since a name on a wrong signature
  changes linkage twice. Follow the class's existing families (`Is_`, `Can_`, `Get_`, `Set_`); a bool returns from `Is_`/`Can_`.
  Reworked functionality keeps its names in inheritors.
- Locals read like intent (`member`, `target`, `old_target`), never numbered type names or decompiler forms.
- Place constructors and the destructor first, overrides beside related methods. Order virtuals to reproduce the vtable, allowing for reversed VC6 overloads.
- Where released original source of a later version exists (for example Renegade or Generals for the Tiberian Sun line), a module with a
  counterpart there follows its shape, names and formatting; the binary still decides behaviour, signatures and layout. Code refactored before
  that release adapts the convention rather than copying the name. Copy no comments.
  Mark each such function or class with `// Counterpart: <game> <path> <name>` under its address lines (for example
  `// Counterpart: Renegade Code/Commando/NAT.cpp FirewallHelperClass::Get_Local_Chat_Connection_Address`), so its comments can be found later.
  Where a dropped comment block leaves blank lines, keep one.
- Keep one blank line before every function, also where a comparison between games reports it as a difference.
- Do not rearrange code only to make the difference between two games smaller (no `goto`, no inverted tests for indentation). Where a shared
  function can take one form, use the Tiberian Sun form; change it only when another game needs a different form to match and that form matches in all.
- Outside decompilations may supply bodies; port them and clean them into our names, types, headers and style. Never take their identifiers,
  comments or data placement. A name that happens to equal theirs is applied only on our own evidence.

## Code shared between games of one line

- Keep the same retail code alike across games. Apply and measure changes together. Use a form required by one game if the others match equally well.
  Keep differences where measurements require them.
- Show real differences plainly. Do not hide a different value, type or call behind a shared `#define`, typedef, constant or wrapper.
- Code that a later game dropped: delete code that belongs only to an expansion the later game never had; keep a minor or medium change behind `#if 0` or
  the file's own disable macro; remove the old version outright when the later game reworked the system.

## Porting a body

Port the source body's syntax tree: the same statements in the same order; the same declarations (named locals, held conditions, temporaries);
the same expression forms and operand order (`x += 1` is not `x = x + 1`; `a < b` is not `b > a`); the same loop, branch and early-exit
structure; the same casts; the same helper placement (called or inline, unit-local or header). Identifiers, whitespace, line breaks, optional
braces and parentheses, and comments are ours.

While the function still compiles to the same bytes, these changes are allowed: a literal becomes our enumerator or named constant (or a new enum);
a raw offset or pointer cast becomes our member, accessor or type; a `goto` becomes structured flow unless that measures lower (see
[style](../core.md#style-and-documentation)).

## Mapping and data

- Data belongs to the object whose range in the binary contains it, never to the module where another reconstruction put it. A global with a
  dynamic initializer sits in its source file between the same functions as its `_$E` initializer sits in the binary.
- Map every byte of every section. Grade each range: attested (relocations, references, link-map contributions, strings) or inferred (neighbours,
  unit order, counterparts in sibling games, sizes). Map padding as padding and imports as imports. List ranges with no basis; never fake them,
  and never unmap rows to tidy up.
- Link order is a hard constraint: each module has one contiguous range per section, in the same module order in every section. A row between
  module A's and module B's ranges belongs to A, B or a module between them.
- In the Tiberian Sun line, modules link alphabetically except for library folders, which stay together. A new name must sort between its link neighbours.
  Elsewhere follow the game's evidenced link order. An object with only header constants or no contributions (an editor unit) stays a module.
