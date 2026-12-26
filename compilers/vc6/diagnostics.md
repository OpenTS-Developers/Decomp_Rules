# Native VC6 diagnostic evidence

These checks apply to the pinned i386 C++ release profiles with CL 12.00.8168, C1XX 12.00.8472 and C2 12.00.8447.
Keep other compiler builds, C, PCH and alternate driver switches separate. Use the [research procedure](../../skills/vc6-research/SKILL.md)
and [diagnosis procedure](../../skills/vc6-diagnosis/SKILL.md) before applying a compiler explanation.

## Capture and replay

**Verified on the three workspace VC6 profiles.** The driver can redirect front-end output with `/d1il` and consume it with `/d2il`.
On this native driver, capture writes the five streams and exits with C1083 for its missing original seed. Only the specific missing-seed
diagnostic with validated streams is expected. The path length matters. Preserve the normal working directory layout, relative source,
TEMP width, six-character prefix and fresh compiler PDB. A changed-source probe distinguishes a real replay from a fresh compilation.

A replay object can name the capture type server while the feed writes another PDB. Verify the object's type-server identity against
the active MSF stream, separate from the feed PDB. Compiler equality requires section flags, auxiliary extents, data and relocation
identities in addition to normalized digests. It does not certify line tables. Use an ordinary build to check the original program.

## Inliner checks

**Verified on isolated arithmetic probes.** Under the [inline expansion model](rules.md#inline-expansion) a plain 12-update body reached
the measured candidate site and expanded. At 13 updates the caller kept the direct transfer without an observed candidate there.
The explicit inline cases at 75 and 76 updates both reached the gate. Costs 992 and 1005 straddled a budget of 1000.
One-update bodies cost 30 and expanded at all 79 sites. Before 60 eight-update leaves, adding 90 tiny calls raised the caller estimate
from 745 to 1825 and the number of paid expansions from 12 to 30. A refusal before the measured gate cannot be assigned a budget cause.

Use [cost windows](../../skills/vc6-inline/SKILL.md) only under fixed order, eligibility, depth and argument assumptions.
Downstream budgets change with earlier decisions. Stop at a new acceptance. A newly reachable subtree may change later costs.

## Earlier optimizer state

**Verified on the standalone conditional-expression fixture with the RA2 release profile.** At the global optimizer entry (C2 RVA 13615 hex)
the DWORD at RVA 9F120 was zero for the first visit and one for the following visits. It was one on return at RVA 683CC.
With no prior optimized function the first caller loaded an argument and pushed it immediately. With an optimized predecessor the caller
loaded a second address before the push. Its size changed from 27 to 28 bytes. Disabling global optimization on the predecessor restored
the original output while keeping the observed caller handle fixed. This is a compilation-order effect under these controls.
It does not establish a general cause of instruction scheduling.

At one declaration insertion point, offsets 0 through 63 moved all observed optimizer function handles by the expected amount.
Every normalized unit stayed identical. Four streams admitted a disjoint 16-bit increment model on those captures.
The DB stream required separate signature handling. The test compares byte predictions to natural captures. It establishes neither a complete
record schema nor a period for register allocation. Use [state experiments](../../skills/vc6-state/SKILL.md) for a new hypothesis.

## Handle translation

**Verified on the bundled positive probe and isolated C++ units with the pinned native compiler.**
Use the [context procedure](../../skills/vc6-state/SKILL.md) and `ws handles`. The workspace driver and C2 are unmodified on disk.
A hardware breakpoint observes the normal decoder return at C2 RVA 1C992 hex. The alternate path is unsupported.
A controlled replay changes selected return values in the compiler child and adjusts the table limit in a private GL copy.
This permits changes across the short and extended encoding boundary without moving the surrounding records.

A decoder return address alone cannot classify every value. At one site, 1D47F hex, a small ordinary pair preserved IDs 76 and 194
while two other IDs advanced with the declarations. Calibrate per source and insertion point. Preserve zero, fixed IDs and non-handle fields.
For a shift hypothesis require the same calls in order, and the same value or exactly the requested increment at every observation.
Any conflicting identity, changed sequence, high-water mismatch, failed inert control or changed whole-unit result invalidates the prediction.

On the two-loop fixture, a uniform +33 shift changed two bodies, one from 610 to 606 bytes. A shift before the ninth array declaration
produced a different object. Both whole-unit results agreed with their separate ordinary witnesses. Moving the 14 observed address IDs alone
reproduced the uniform result. Moving the other 40 movable IDs alone reproduced the original. The capacity-only control also reproduced the original.

In the observed optimizer path, address operands of kind 3 use the low six bits of the symbol handle for the constant bucket.
Integer operands of kind 7 use the low six bits of the constant. Kind 4 has a static decoding path but no positive fixture here.
Buckets are visited in ascending order in the observed release pass. In the first loop the initial 11 reused live-range keys
are the reverse of the 11 released keys. With the uniform shift, the first reused key changes from 10 to 2.
The numeric traversal order of the later allocator walk can remain unchanged as the values assigned to those keys change.
The measurements establish sensitivity to this set of IDs. They do not prove which later allocator choice caused every byte difference.

**Verified on 16 real units (tibsun, ra2, yr) with the pinned compiler.** A unit whose classes have RTTI breaks the shift hypothesis. After 13 added
typedefs the logs hold the same calls per site, but the last few hundred IDs (`??_R*` data, `W3` adjustor thunks) belong to other symbols and the
records follow another order. The front end numbers these generated symbols in an order that depends on the existing numbering. One ordinary
declaration therefore permutes IDs as well as shifting them, and a replayed shift of the old capture is not that source. Units without such
classes (code/crc, code/hsv) pass. Use `ws shift` for the others.

**Verified on three functions (ra2 house and unit, tibsun mapgen).** K and K+64 added typedefs on one line gave the same instructions and
relocations in all eight measured pairs, exact and inexact, as the 64 buckets above predict. Treat the period as a working rule: check it on the
function before relying on a sweep of 0 through 63 (`ws shift --sweep` does). The window can be narrow: a sweep of the tibsun VeinholeMonsterClass
destructor gave the known loss at K=27 through 33 only, after counts up to 7 had shown nothing.

A selective map is a forced trial. The observations cover the decoder calls reached in the tested input. They do not enumerate all
implicit or generated IDs. A changed source can also reorder emitted records and break the suffix hypothesis. Keep the failed case
and investigate its first divergence before attempting to interpret any downstream variation.

## Operand order of tied sums

**Verified on `Create_WOL_Game` (ra2 and yr) by reading the keys in the pinned C2.** The operands of a commutative sum are sorted by key,
descending. When the Ershov number and the leaf count tie, the 16-bit hash decides, and it comes from C2's own per-function number `n`,
not from the front-end ID: `n * 64` for a compiler temporary, `n * 32` for a local or for the address of a global (each modulo 65,536).

- `n` comes from pools of 32 consecutive numbers per kind of symbol (locals, addresses, temporaries). A pool is created when the previous one of its
  kind is full, so the 33rd local or address gets a number behind every pool that exists by then. One more local can move a number from 255 to 512.
- A temporary's hash wraps at 1,024, so the order can flip back when a function needs one or two more pools.
- Swapping the operands in the source, renaming and moving global declarations had no effect here, as these keys predict.
- Code that the compiler discards (`if (0)` around inlined calls) still takes temporaries, and need not move the locals. A sum that only such code
  corrects suggests that the original had discarded code there. It does not show what that code was, so it is no reason to add any.

## Frames and branches

Use [frame and control-flow evidence](../../skills/vc6-flow/SKILL.md) to compare direct edges and stack accesses.
An instruction displacement can move when the destination row still aligns. A stack address may move with the prologue or an outgoing argument.
Require evidence for the affected value and earlier calls. Without a verified allocator trace, retain register pressure, spills and scheduling as hypotheses.
