# Order inside an object (VC6)

- Per-object `.bss` order has two parts. The hashed part is sorted by the compiler's name hash (1024 buckets; ties come out reversed). Its key is
  the plain name for file statics and namespace-scope globals, and the full decorated name for class static members and function-local statics.
  Variables explicitly initialized to zero (`= 0`, `= NULL`, `= FALSE`), function-local statics included, follow in declaration order. `/Yu`
  (PCH) reverses creation order and drops unused header constants, which retail does not show. A retail order that our names cannot produce
  means the retail names or kinds differ. Seen on: VC6 (TS, RA2; compiler probes and retail).
- A `static` function's code is emitted later than its place in the source (after the code that uses it), but its function-local statics keep their
  source order. When a local static's data comes too early in retail, first move the function; moving the data to file level
  is the last resort. Non-static functions and members are emitted in source order; one before its first user is not `static`.
  Seen on: VC6 (TS, RA2, YR; init.cpp).
- Code order inside an object: ordinary functions in source order, then inline class members in the order of their bodies in the class, then
  deleting destructors, then the inlines and templates that these use. So an inline member whose retail address lies below an ordinary function
  of the same object is an ordinary function of that `.cpp`, and wrong order between inlines means wrong order in the class.
  A template group's place is set by the first complete use: with `vector.h` seen, an `extern` or a member of type `DynamicVectorClass<X *>` counts,
  so header order, class order and a header's own `extern` list decide it. In a class template, bodies written in the class come before bodies
  written below it. A deleting destructor followed by ordinary functions of another class suggests two objects.
  Seen on: VC6 (TS, RA2, YR; loco, globals, mschoice, typelist.h).
- More on that order: the inlines come in rounds, one per level of reference; inside a round, inlines used by one function come in definition order,
  otherwise by first use. An unused header inline still counts as a user of what it calls. A compiler-generated copy constructor or `operator=`
  comes later than a written one, so its place tells which it was. Seen on: VC6 (TS, RA2, YR; vector.h, wdt, wonline, rules).
- Fix order through includes, but keep the order of the dynamic initializers: header constants are initialized in include order, and retail shows
  it (`_rect.h` first in YR house). Compare what each initializer writes, not its `_$E` number, which the compiler assigns.
  Seen on: VC6 (RA2, YR; house, netshare).
- VC6 puts neighbouring virtual overloads (same name, other parameters) into the vtable in the reverse of their declaration order; code keeps the
  declaration order. Two inline virtuals whose vtable order and code order disagree are therefore overloads of one name.
  Seen on: VC6 (RA2, YR; multiplayer.h Set_Campaign_Info).
- The order of a unit's RTTI records (`??_R0` in `.data`, `??_R1`-`??_R4` in `.rdata$r`) follows the compiler's own numbering, not the source: unused
  `extern int` declarations alone reorder whole classes against each other. Do not chase it in source while the vtables themselves are in order.
  Seen on: VC6 (YR; base, brain, abstract, fog and others, compiler probes).
- VC6 aligns a zeroed variable of 8 or more bytes to 8. A counter that is 8-aligned in retail with 4 unused bytes after it is therefore a structure,
  such as the audio library's `Lock` (a counter and a debug pointer), and not an `int`.
  Seen on: VC6 (RA2, YR; vox).
