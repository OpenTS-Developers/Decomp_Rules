# Allocation, frames and aggregate lifetimes: Crimson C2 research

## Scope and evidence

This is an adapted diagnostic reference, not a validated Dune compiler rule set.
The donor is banteg/crimson at `a4c02f0cc4b1fb75bcbc5dc624dcad3bfd30ea66`, analysing **C2 12.00.8966**.
Dune's installed candidate toolchain is **VC5 CL 11.00.7022**; the original profile remains module-specific.
The [VC5 frame study](../internals.md#47-frame-packing-and-incoming-homes) independently confirms the slot rules and thresholds in sections 3 and 4.
All thresholds, pass ordering, internal addresses and numerical models below belong to that donor build.
Most experiments used `/O2 /GB` or `/O2 /G5`; x87 allocation examples generally exclude `/Op`.
Do not silently extend a result to another CPU option, front end, runtime, optimization profile or compiler revision.

- **Static** means upstream read the donor compiler's disassembly/IL; it is not a measured target-source result.
- **Trace/probe** means upstream reports a compile or preserving observer run. We have not independently replayed it.
- **Hypothesis/negative** identifies an inference, unresolved source spelling or failed control.
- An upstream byte-exact result establishes reachability in that experiment, not original authorship or behavioral verification.

Use source experiments only when original operands, lifetimes and contracts support them. Do not add ballast, dummy aliases,
volatile qualifiers, artificial escapes, unrelated stores or changed arithmetic to force an allocator result.
Stack reservation does not establish a source type, declared array capacity or extra backing storage.
Audit target reference bounds, data and relocations before interpreting a source mismatch.

Source: [donor allocation overview](https://github.com/banteg/crimson/blob/a4c02f0cc4b1fb75bcbc5dc624dcad3bfd30ea66/tools/match/c2/compiler/regalloc.md)

## 1. Distinguish global allocation, local rotation and late memory splits

**Fingerprint:** registers change throughout an otherwise similar function, or consecutive short-lived loads cycle among EAX, ECX and EDX.
**Mechanism, static:** global webs are scored and allocated before local temporaries. Calls exclude volatile registers from ranges
live across them; byte uses restrict candidates to EAX/ECX/EDX/EBX. Unconstrained global selection starts
EAX, ECX, EDX, ESI, EDI, EBX, EBP, subject to preferences and interference rather than a fixed source-variable order.
The `/Ot` local allocator has a function-wide EAX/ECX/EDX rotation; taking a preference does not advance its cursor.
A later memory-operand split walks backward within each block and has its own cursor, reset per block.
**Supported experiment:** restore a measured snapshot across a call, actual narrow use or evidenced helper expansion; inspect which stage changes.
**Limit:** declaration shuffling alone is weak evidence. Reusing a source variable can still create independent webs and registers.

Source: [regalloc.md](https://github.com/banteg/crimson/blob/a4c02f0cc4b1fb75bcbc5dc624dcad3bfd30ea66/tools/match/c2/compiler/regalloc.md)

## 2. Frame mode precedes any interpretation of offsets

**Fingerprint:** mirrored slot order, EBP becoming a general register, `and esp,-8`, delayed saves or `push ecx` frame allocation.
**Mechanism, static:** optimized packing, unoptimized reference-order homes and edit-and-continue layouts are different paths.
Under `/Og /Ot`, double-alignment scoring weights double references by loop depth; reported triggers are score ≥250,
or >15 without double-parameter reads. Parameter access and pressure can restore a frame pointer.
Unoptimized autos follow the symbol stream and use four-byte rounded reservations; optimized homes do not follow declaration order.
Final lowering can turn `sub esp,4` into `push ecx`; that instruction need not preserve a meaningful ECX value.
**Supported experiment:** compare the established target flags and actual double/call/EH requirements before changing local declarations.
**Limit:** upstream also describes `/ZI` padding, EH homes and shrink-wrapped saves; none identifies a missing user object by itself.

Source: [frame.md](https://github.com/banteg/crimson/blob/a4c02f0cc4b1fb75bcbc5dc624dcad3bfd30ea66/tools/match/c2/compiler/frame.md)

## 3. Packed-frame ordering and the strongest reported replay

**Fingerprint:** many stack operands move together despite unchanged calculations.
**Mechanism, trace/probe plus static:** packing counts post-allocation references before jump optimization and scheduling.
Weights are unweighted reference counts, not execution frequencies. Fields count for their parent object; calls add no weight.
Inline-asm memory-effect operands can count alias-set members. Pre-homed EH objects are excluded.
The object list is size-ascending, then count-descending; a tie retains the object that reached that count first in the walk.
**Upstream reported measurement:** replay matched list order and every offset for 93 functions / 1,833 objects;
11 frames used density sorting. Eight synthetic controls and two large worked functions supplied additional checks.
A byte-based ESP tracker agreed with 679/679 and 104/104 annotated operands in two validations.
**Supported experiment:** inventory actual stores, reloads and address operands; predict the changed object's weight before rebuilding.
**Limit:** these are upstream sample results, not universal coverage. Final-code counts differ after peepholes; the reported worked case differed by 0–4.

Source: [frame-model.md](https://github.com/banteg/crimson/blob/a4c02f0cc4b1fb75bcbc5dc624dcad3bfd30ea66/tools/match/c2/compiler/frame-model.md)

## 4. Sharing, density sorting and parameter homes

**Fingerprint:** a local occupies a dead argument home, a larger object grows an existing slot, or equal-density slots exchange positions.
**Mechanism, trace/probe plus static:** parameters are tried first where permitted; local slots are searched newest-first.
A local can join a noninterfering slot when its size is at most twice the slot size; joining grows size and adds weights.
For FPO/aligned frames, parameter reuse is undone at raw local bytes ≥`0x70`. Raw bytes >`0x80` trigger density sorting.
The density key is integer `weight*1000/size`; the donor quicksort is unstable, so equal-density order depends on the complete input.
EBP frames put smaller members at the slot's high end; FPO/aligned frames put them at its base and allocate slots in reverse order.
**Supported experiment:** correct an evidenced object's scope or copy lifetime, then replay the whole slot list, not just the displaced pair.
**Limit:** a four-byte home can hold narrow data, a spill or reused objects. Neither slot size nor a frame delta proves a declaration.

Sources: [frame.md](https://github.com/banteg/crimson/blob/a4c02f0cc4b1fb75bcbc5dc624dcad3bfd30ea66/tools/match/c2/compiler/frame.md),
[frame-model.md](https://github.com/banteg/crimson/blob/a4c02f0cc4b1fb75bcbc5dc624dcad3bfd30ea66/tools/match/c2/compiler/frame-model.md)

## 5. Stores surviving promotion are not automatically spills

**Fingerprint:** a value remains in a register while an apparently dead copy is stored and its slot is immediately reused.
**Mechanism, trace/probe:** promotion marks individual operands. Overlapping float/integer views, lowered aggregate copies,
conversion temporaries, parameter homes, store-backs and split ranges can leave or create memory stores after that pass.
Late register-value forwarding removes loads, not their source stores; late temporary forwarding has narrower class-3 eligibility.
**Supported experiment:** recover an evidenced small aggregate's implicit copy rather than replacing it with scalar field assignment.
Upstream reports a four-byte float-wrapper copy reproducing a 1,148-byte body exactly, with 340 correct references and no problems.
Eight of nine predictions held; a const-reference case refined the explanation from by-value passing to the implicit aggregate copy itself.
**Negative/limit:** plain pointer copies and many dead copies disappear early. A separate pointer-store witness needed a late-lowered copy;
no natural plain spelling was found. Its byte-loop/variable-size-copy and volatile witnesses are diagnostics, not source recommendations.

Source: [post-promotion-stores.md](https://github.com/banteg/crimson/blob/a4c02f0cc4b1fb75bcbc5dc624dcad3bfd30ea66/tools/match/c2/compiler/post-promotion-stores.md)

## 6. Constants and widened narrow arguments

**Fingerprint:** a function-wide zero/one register changes, especially EBX, while byte stores feed dword argument pushes.
**Mechanism, static with trace controls:** eligible immediates share a candidate by value, ignoring type; a byte use narrows its allowed registers.
Under `/Ot`, qualifying memory uses save 1, loads cost 1, and loop weighting applies. Register moves/pushes do not themselves add that saving.
The later constant-only-register cleanup removes registers with net constant score ≤2; do not confuse that score with first-pass benefit.
Widening a narrow argument can create a dword parent and byte part. Byte definitions and dword reads then belong to different candidates,
and block-end demotion returns the byte definitions to memory. A byte-only constant live across calls may consequently constrain EBX.
**Supported experiment:** verify the real narrow local and parameter widths; compare a genuinely evidenced own-width read or conversion.
**Negative/limit:** scope, `register` and literal spelling did not remove this pattern. Adding `!=0` can change code and semantics; it is not a patch.

Source: [constant-candidates.md](https://github.com/banteg/crimson/blob/a4c02f0cc4b1fb75bcbc5dc624dcad3bfd30ea66/tools/match/c2/compiler/constant-candidates.md)

## 7. Invisible ranges can change priorities without adding instructions

**Fingerprint:** unchanged final local code accompanies different allocation elsewhere.
**Mechanism, trace/probe plus static:** global priority includes P, the distinct candidate ranges referenced by real tuples in a block.
Address components, reloads, constant loads and spill stores count; physical registers do not. P is recomputed after splits.
A range pruned after initial scoring affects only that scoring; a deferred constant or surviving copy can affect later rescorings too.
A copy may survive scoring, obtain the same register at both ends and vanish as a self-move. Early-coalesced copies never contribute.
**Supported experiment:** restore an evidenced loop-carried assignment or repeated constant use; distinguish early elimination from late removal.
**Negative/limit:** ordinary dead locals and single-use aliases usually disappear before scoring. No final instruction count can reconstruct P alone.
The proposed placement rule for constant loads remains inferred; the join-load helper was not decoded.

Source: [invisible-ranges.md](https://github.com/banteg/crimson/blob/a4c02f0cc4b1fb75bcbc5dc624dcad3bfd30ea66/tools/match/c2/compiler/invisible-ranges.md)

## 8. Read a slot partition against interference, not decompiler variable names

**Fingerprint:** candidate locals map to several parts of one native home, or two allegedly independent objects conflict everywhere in a loop.
**Mechanism, observed conflicts with partly static liveness explanation:** partial aggregate stores and integer-typed stores to float views
can fail to kill the whole object. Such objects may become loop-wide, unlike locals killed by ordinary floating stores.
Upstream aligns candidate listing references with native instructions, subtracts member offsets and tests the resulting partition against conflicts.
**Supported experiment:** merge genuinely reused roles, or restore a measured aggregate, only after checking all references and simultaneous lifetimes.
A 16-byte colour home with only its alpha referenced explained a density anomaly; that is a layout hypothesis supported by the surrounding uses.
**Limit:** alignment votes can mispair instructions. Reconstructing types solely from density would be circular.
The initial missing-eight-byte explanation was corrected later: it was a missing eight-byte slot, not the earlier proposed pair of changes.

Sources: [native-slot-partition.md](https://github.com/banteg/crimson/blob/a4c02f0cc4b1fb75bcbc5dc624dcad3bfd30ea66/tools/match/c2/compiler/native-slot-partition.md),
[pr-spill-order.md](https://github.com/banteg/crimson/blob/a4c02f0cc4b1fb75bcbc5dc624dcad3bfd30ea66/tools/match/c2/compiler/pr-spill-order.md)

## 9. A pointer used after its loop can explain a real spill

**Fingerprint:** `lea; store home`, region reloads, then a later access through a pointer left over from an earlier loop.
**Mechanism, trace/probe:** address substitution fails if the pointer stays live across a latch that changes its base IV.
A surviving range spanning largely unused regions can become unprofitable, split and demote to a class-3 home.
Upstream traced a one-store/three-reload home of weight 4, with demoted pieces at benefit −2 and priority −409.
**Supported experiment:** preserve the actual observed stale-pointer use. Do not replace it with a tidier recomputed address just because values coincide.
Combining recovered lifetimes and shared aggregate roles reached the reported native `0x19c` frame; one series improved 42/174 mapped offsets to 83/169.
**Negative/limit:** a diagnostic pointer escape kept a register but did not produce the spill. Hand cursors changed IVs instead.
Correct frame size still left unresolved references and equal-density ordering; it was not a complete function match.

Source: [pr-spill-order.md](https://github.com/banteg/crimson/blob/a4c02f0cc4b1fb75bcbc5dc624dcad3bfd30ea66/tools/match/c2/compiler/pr-spill-order.md)

## 10. x87 memory homes can come from nesting failure, not register exhaustion

**Fingerprint:** `fst [home] ... fld [home]` replaces a retained ST value even though the expression never fills all eight stack entries.
**Mechanism, trace/probe plus static:** the donor's x87 allocator scores candidates, then requires LIFO-compatible lifetimes.
A float definition scores +2; a qualifying final load into compare/store adds +1; reload/spill costs are −1/−2, with loop weighting.
Ordinary float uses add zero. Double scoring differs; copying the float formula to doubles is wrong.
Crossing a previously placed lifetime can force splitting. A float definition piece often scores zero and a reload piece ≤0, so both become memory.
Calls and depth pressure have separate split rules. The later FXCH rescheduler rearranges stack identities; it is not the spill allocator.
**Supported experiment:** recover the original statement boundaries, repeated use and compare/store consumer before changing FP types.
**Limit:** `/Op` changes candidate eligibility and round-trip folding. A separate held range beginning at a memory load remained without a natural source.

Source: [x87-spills.md](https://github.com/banteg/crimson/blob/a4c02f0cc4b1fb75bcbc5dc624dcad3bfd30ea66/tools/match/c2/compiler/x87-spills.md)

## 11. Held vector lanes depend on alias exposure and helper structure

**Fingerprint:** y is computed before x, both stay live, then x and y are stored in that order.
**Mechanism, trace/probe:** a two-value inline setter initially defines parameters before stores. Forward propagation moves x to its store;
an intervening x store can block propagation of y when it aliases memory read by y's expression.
Destination exposure and pointer provenance matter. Incoming pointer parameters, direct globals and nested destinations were negative controls
in the tested contexts; a destination and computed pointer in the same nested scope could retain the held lane.
Passing the scale once by value for both lanes produced `fld scale; fld st(0)`; a reference-based lane read reproduced a required reload.
**Supported experiment:** test an evidenced setter/constructor or operator, destination scope and receiver provenance as a unit.
**Limit:** scope-class construction and the reference reload were not fully traced. Exact emitted sites still allowed unwanted tail merges elsewhere.

Source: [x87-held-lanes.md](https://github.com/banteg/crimson/blob/a4c02f0cc4b1fb75bcbc5dc624dcad3bfd30ea66/tools/match/c2/compiler/x87-held-lanes.md)

## 12. Sibling fields and single-use loads change propagation

**Fingerprint:** an earlier cosine argument forces a later scale into memory, or sine/cosine recompute an apparently common angle.
**Mechanism, trace/probe:** storing another field of the same parent kills pending propagation of the earlier field.
Upstream's two-field experiment reproduced the x87 instruction/operand order in four arms, but grew the frame and lowered the overall score.
Separately, a single-use float local holding a load propagated with an internal FROUND. That changed downstream value-number ownership,
preventing arithmetic CSE while emitting no extra round instruction; the reported local blood-offset sequence became identical to native.
**Supported experiment:** use an independently supported aggregate relationship or actual single-use snapshot; check FP rounding and load semantics.
**Negative/limit:** named scalar/double substitutes did not reproduce the sibling-field kill; reversing field-store order lost it.
A cast of a plain float lvalue did not reproduce the FROUND/CSE result. Neither mechanism identifies the original type or author spelling.

Sources: [x87-memory-values.md](https://github.com/banteg/crimson/blob/a4c02f0cc4b1fb75bcbc5dc624dcad3bfd30ea66/tools/match/c2/compiler/x87-memory-values.md),
[load-recompute.md](https://github.com/banteg/crimson/blob/a4c02f0cc4b1fb75bcbc5dc624dcad3bfd30ea66/tools/match/c2/compiler/load-recompute.md)

## 13. Small copies and by-value results carry different evidence

**Fingerprint:** two dword loads group before stores, or only later vector lanes undergo integer copy traffic.
**Mechanism, trace/probe plus static:** eight-byte copies lower low-half-first as load/store pairs; scheduling can group independent loads.
Same-root disjoint field alias records supplied that independence. Separate roots or indexed forms retained dependencies despite similar addresses.
One upstream near-match rose from 99.7758% to reported byte-exact by consistently using the evidenced object pointer for radius and vector copies.
For larger returned aggregates, block versus field-copy IL matters: CSE/DCE often erase return copies, while whole-object consumers or kills retain them.
A named-result copy appeared before optimization in tested inline expansions; constructor-return could construct directly in the return slot.
**Supported experiment:** restore an evidenced copy constructor, aggregate assignment or pointer receiver; compare hidden-return ABI and callers too.
**Negative/limit:** scalar field copies got the right schedule but a wrong address in one control. Roughly 300 upstream variants failed to retain
one partially surviving field-copy shape. Do not promote the notes' broad “no NRVO” wording beyond the observed donor cases.

Sources: [small-aggregate-copies.md](https://github.com/banteg/crimson/blob/a4c02f0cc4b1fb75bcbc5dc624dcad3bfd30ea66/tools/match/c2/compiler/small-aggregate-copies.md),
[aggregate-temporaries.md](https://github.com/banteg/crimson/blob/a4c02f0cc4b1fb75bcbc5dc624dcad3bfd30ea66/tools/match/c2/compiler/aggregate-temporaries.md)

## 14. Alias limits can cause nonlocal allocation changes

**Fingerprint:** distant field scheduling or kept `lea` pointers change after legitimate helper/type recovery elsewhere in a very large function.
**Mechanism, static with trace controls:** field records key on parent class, offset and size, not type; at most 96 ranges per class are recorded.
Existing records remain reusable after that cap. Field records survive only for classes with a ranged destination.
A separate cached-root class limit is `0x400`; new roots can collapse to universal class 1. Unknown-root accesses have a separate fresh-class path.
Field collection also has a `0x400 - class_count` budget, whose unsigned subtraction can wrap above the class limit.
Class-1 stores/call effects can block address substitution even for otherwise register-resident pointer bases.
**Supported experiment:** census actual surviving helpers, scopes and roots; test an evidenced aggregate copy when one index computation is observed.
**Negative/limit:** `register`, const pointer spelling, simple copies and inline pointer aliases did not retain the desired pointer.
An upstream code-free class inflater reproduced multiple signatures but is explicitly diagnostic; it is not acceptable reconstruction source.

Sources: [alias-field-records.md](https://github.com/banteg/crimson/blob/a4c02f0cc4b1fb75bcbc5dc624dcad3bfd30ea66/tools/match/c2/compiler/alias-field-records.md),
[unfolded-field-pointers.md](https://github.com/banteg/crimson/blob/a4c02f0cc4b1fb75bcbc5dc624dcad3bfd30ea66/tools/match/c2/compiler/unfolded-field-pointers.md)

## 15. Class-budget models remain incomplete source recovery

**Fingerprint:** value-style helpers improve native-shaped blocks only in a deliberately collapsed alias regime.
**Mechanism, trace/probe:** surviving scope markers, symbols and pointer roots all consume classes. Eliminated helpers need not consume any.
Upstream counted 150 markers and 361 symbols, with first pointer class 515; plausible SDK-derived constructs added 307 classes to reach 822.
That still lacked 202 classes to reach the model's all-root-collapse condition. SDK evidence belongs to Crimson, not Dune.
**Supported experiment:** recover helpers already justified by target evidence, then measure whether their real IL explains the regime.
**Limit:** the reported 96.33% stack-masked result still used 102 diagnostic inflater calls, had raw score 67.02%, reference problems and a wrong frame.
The natural set alone did not cross the threshold. Rejected velocity/colour forms and neutral helpers prevent a monotonic “more helpers is better” rule.

Source: [pu-alias-budget-sources.md](https://github.com/banteg/crimson/blob/a4c02f0cc4b1fb75bcbc5dc624dcad3bfd30ea66/tools/match/c2/compiler/pu-alias-budget-sources.md)

## 16. Symbol identity, per-arm weights and a refuted scope fix

**Fingerprint:** identical final tails remain separate, or duplicating a supported per-arm argument build moves unrelated frame homes.
**Mechanism, trace/probe:** cross-jumping compares stack-object symbols, even if packing gave different objects identical addresses.
Frame weights are counted before merging: duplicating a build plus call added three vector references; duplicating only the call address added one.
For the donor pair merger, non-whole-block tails with zero counters must exceed the 20-byte running-sum threshold; exactly 20 can fail.
**Supported experiment:** restore demonstrated per-arm calls and genuine local lifetimes, then inspect rotation, symbol identity and packing together.
**Negative/limit:** splitting one shared vector into block locals prevented unwanted merges but lost held y lanes and aim memory stores.
Best reported split was 70.29% versus 73.64% baseline. This refutes the earlier proposal as a complete source explanation.
A later-call escape control also contradicted simplistic “dead after last direct use” reasoning. A possible single 16-byte object remained a hypothesis.
These notes corrected an ESP tracker that mishandled deferred cdecl cleanup; revalidate offsets before accepting any inferred partition.

Sources: [slot-sharing-symbols.md](https://github.com/banteg/crimson/blob/a4c02f0cc4b1fb75bcbc5dc624dcad3bfd30ea66/tools/match/c2/compiler/slot-sharing-symbols.md),
[per-arm-frame-weights.md](https://github.com/banteg/crimson/blob/a4c02f0cc4b1fb75bcbc5dc624dcad3bfd30ea66/tools/match/c2/compiler/per-arm-frame-weights.md),
[pu-move-delta-split.md](https://github.com/banteg/crimson/blob/a4c02f0cc4b1fb75bcbc5dc624dcad3bfd30ea66/tools/match/c2/compiler/pu-move-delta-split.md)
