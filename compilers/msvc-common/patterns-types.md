# Compiler patterns: widths, types, arithmetic and floating point

Each entry says which compiler it was seen on. On the other one it is untested: a place to start, not a fact. Use the original bytes, the target build
profile and a measured source experiment to decide each site. Other topics: [index](README.md).

## Widths, types, and arithmetic

### Narrow values in wide homes

Seen on: VC6 (Tiberian Sun)

A word local can use dword home operations with unused high bits, while every meaningful read remains word-sized. A full-width local with casts at use sites need not reproduce it. Confirm narrowing at the store versus during arithmetic.

Two byte roles sharing one home can be one reused source variable. A four-byte home does not by itself establish int or bool.

### Flags and real bool locals

Seen on: VC6 (Tiberian Sun)

A byte flag test versus a full-width mask can reflect a narrow local, member, or union view. Decode the mask and accessed bits before introducing a cast.

A materialized `setne al; test al, al` can indicate an actual bool local that pseudocode flattened into a condition. Casts at the condition may fold instead. A Win32 BOOL/int is a different type and width from C++ bool.

#### bool, unsigned char, enum and int forms

Seen on: VC5 and VC6 (31 probe functions at `/O2`)

`cmp x, 1` needs a source compare with 1, also for enums. `typedef int bool` with enum constants compiles like int.
An enum type also compiles like int, except in VC6 C++: `enumFlag == (a > 3)` adds `and eax, 255`.
In VC5 `if (Helper())` keeps `sete al; test al, al` for an inlined helper with a 1-byte result and folds for int or enum. VC6 folds both.
An inlined `a == b ? true : false` folds for bool, not for unsigned char (VC5).

### Signed division and shifts

Holds for any compiler (C and C++ arithmetic).

Unsigned multiply-high/shift division and signed correction sequences constrain the expression's promoted type. Do not add signed casts to unsigned time/counter arithmetic without evidence. Recover cumulative subtractive constants and negative divisors from instructions.

Signed division rounds toward zero; an arithmetic right shift can round differently for negative values. Signed modulo and bit masks likewise need range evidence before substitution.

### Union masks and byte encodings

Seen on: VC6 (Tiberian Sun)

A full dword union read followed by a narrowed high-byte mask can originate in a full-width member mask that preserves upper bits. Masking the word member may fold differently and changes which bytes are preserved. Recover the actual source member and mask width rather than the cheapest instruction spelling.

### Declared types can change scheduling

Seen on: VC6 (Tiberian Sun)

An int-valued expression assigned to unsigned, or int assigned to long, can introduce conversion nodes even when the target widths and final visible instructions coincide. The result type changed a whole OR-chain's scheduling in a recorded case; a long/int change altered inline decisions elsewhere.

On Win32, int and long have the same storage width. Do not describe the recorded int-to-long estimator effect as storage widening. Explicit casts were not interchangeable with changing the local's declared type in that experiment.

### Locals versus struct members

Seen on: VC6 (Tiberian Sun)

Single-use scalar byte/float locals can propagate away while member stores in a tiny byte/float aggregate survive. Consecutive byte homes plus masked reloads can suggest a color struct; retained float-rounding stores can suggest float vector members. Aggregate temporaries can also scalarize completely, so absent member stores do not disprove an operator call.

### Compound statements and operators

Seen on: VC6 (Tiberian Sun)

Expression reassociation can merge `x - a + b` into `x + (b - a)`. Interleaved member compound assignments or the target's point/rectangle operators prevented that in recorded cases. Adjacent compounds can re-merge. Verify overflow and FP implications before treating forms as semantically equivalent.

### Operand order is conditional

Seen on: VC6 (Tiberian Sun)

Simple commutative swaps often compiled identically. Recorded exceptions include a call-argument sum, two runtime aggregate operands, and different operator overloads. Other swaps changed surrounding call order and therefore behavior.

Do not globally permute additions or promise that permutations never matter. Test a supported source shape at that site. Never rearrange side-effecting operands to steer a register. On VC5, commutative operand order is decided by front-end ID hashes, not source order; see [ID numbering](../vc5/id-numbering.md).

### Constant-register webs and live ranges

Seen on: VC6 (Tiberian Sun)

For widespread `cmp value, zero_register` versus `test value, value`, trace every use of the disputed register in the original. It may hold another long-lived constant, a snapshot, or a pointer displaced by an extra alias.

Byte zero stores require a register with an addressable low byte on x86. Immediate-versus-register stores can therefore cause real size differences downstream of allocation.

Same-constant source initializations and stores on different branch arms can share a hoisted register. Their source order can decide which initialization supplies it. A mixed read through a member versus an aliasing reference also changed reference-register priority in a recorded case.

Seen on: VC5 (Dune 2000, LoadMission). The threshold is inferred from traces. Check it separately on VC6.

At 100 or more blocks before tail merging, C2 splits groups of at least three ranges together and loads constants such as 0 and 1 at entry.
Below 100 it splits them singly and loads at each use. Check for arms that tail merging removes.
`LoadMission` matched with five `else if` arms with the same body in place of one `||` chain.

### Pointer caching and getter results

Seen on: VC6 (Tiberian Sun)

Caching a member pointer across a call can consume a callee-saved register and require a receiver copy where the base re-read it into ECX. A cached virtual getter can instead make member-address calculation use `lea` rather than `add` plus `mov`.

A property returning an aggregate in its own statement can prevent unrelated member reads from moving before the call. For nested calls with out-parameters, the argument-list form can materialize the later out-pointer before the inner call. Read the actual staging order before choosing hoisted or nested source.

## Floating point and emitted data

### Decode exact values and widths

Seen on: VC6 (Tiberian Sun) for the pool-width example. The representation is IEEE.

A float assignment can use an integer immediate, and some comparisons can use bit-pattern operations. Recognize the float representation; verify the actual compare and its range/NaN semantics before replacing it with integer source.

Match float versus double pool width, expression type, conversion, and spill width. A float-suffixed literal promoted into a double expression can still emit an eight-byte constant containing the widened float value.

### Rounding boundaries

Seen on: VC6 (Tiberian Sun)

`fild; fstp dword; fld dword` can establish a float rounding boundary that direct x87 arithmetic would skip. A scalar float or cast can be forwarded under the active optimization profile; an aggregate member or multiple uses retained the store in recorded cases.

A float local changed a mixed multiply from `fild` plus `fmul` to `fimul dword` in one experiment without a spill slot. This is a clue to static type and narrowing, not a universal opcode-to-type rule.

### Constants, reciprocals, and precision

Seen on: VC6 (Tiberian Sun)

Constant division can fold to reciprocal multiplication. Verify the emitted bits before restoring a readable divisor. A rounded float reciprocal widened to double can differ from dividing a double value by a float divisor.

Recorded double constant expressions folded identically for specific literals and ratios; this does not justify a universal claim of exact IEEE constant folding for every expression/build. Compare bits and the built pool entry. Retain an observed hand-typed approximation when the neat expression differs.

Do not transfer Sun's angle scales or RNG divisors. Recover the target constants and their precision independently.

### Static storage versus pooled constants

Seen on: VC6 (Tiberian Sun)

A named static floating constant and a literal can differ in load order, constant propagation, emitted storage, and `fadd` versus `fmul`. IDA's `static_*` name is not proof of source storage duration.

Identical bits at distinct addresses suggest distinct objects or pools, including a possible static; they do not prove a static because TU boundaries and linker pooling also matter. Check symbols, section provenance, references, and neighboring storage.

### Unreferenced constant blocks

Seen on: VC6 (Tiberian Sun)

Sun's VC6 objects retained function-local initialized static ints even when uses folded to immediates. Neighboring known objects and declaration order helped reconstruct an otherwise unreferenced constant run.

Compare COFF data sections as well as code. No xrefs alone does not identify a function, prove a value's purpose, or authorize new statics. Preserve duplicate entries when independent layout evidence supports distinct storage.

### Sum association and overloads

Seen on: VC6 (Tiberian Sun)

FP sum/product order, scalar float/double parameters, operator overloads, and named component copies can change x87 loads, spills, and rounding. A shared helper can produce different associations at different sites under one build profile. Inspect the site before rewriting the header.

Never classify FP reassociation as harmless solely because the algebra is equivalent. Check the active floating point options and meaningful output boundaries.
