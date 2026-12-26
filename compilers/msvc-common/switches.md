# Switch reconstruction

The VC6 switch bench used CL 12.00.8168, C2 12.00.8447 and Sun Release flags `/Gr /MT /GR /Ot /Og /Oi /Oy /Ob2 /Gf`.
It covered about 40 test functions with assembly/source listings. Larger functions limit some conclusions. The results were not reproduced here and are untested on VC5.

Seen on: VC6 (Tiberian Sun), with the bench profile above. The recovery procedure holds for any compiler. Jump-table ownership in
the reference export is covered by [export repair](../../skills/export-repair/tables-data-relocations.md).

## Dispatch forms

Let `lo` and `hi` be the smallest and largest source case values, `R = hi - lo + 1`, and `L` the number of explicit case labels before body deduplication.

| Observed form | Instruction fingerprint |
| --- | --- |
| Small equality ladder | Cumulative `dec/sub` and equality branches |
| Direct table | Bias; unsigned range guard; `jmp [table + index*4]` |
| Byte index plus pointer table | Bias; range guard; byte lookup; indirect DWORD-table jump |
| Sparse cluster tree | Compare pivot; high/low branches; peeled equality case; smaller tables/ladders |

For the affordable table cases in the bench, the byte form was chosen when:

```text
3 * R - 4 * (L + 1) >= 9
```

Savings 8 produced the direct form; savings 9 produced the byte form. The count is labels before merging, not the final number of target bodies. A wide range with holes can therefore use a byte table even when the explicit bodies repeat.

The bench reported compare chains for one to three cases, and cluster trees when the total range was too expensive. It did not establish a complete range/density/capacity rule for every switch. Do not apply the formula as a universal chooser outside its measured profile.

A bias plus unsigned `ja` can reject both values below the minimum and above the maximum. Recover values from the bias and guard, not just visible pseudocode cases.

## Table contents

Direct tables list every in-range value in numeric order. Holes and out-of-range dispatch normally target the default or post-switch join.

The recorded byte form assigned indices by ascending case values/groups, with the default index last. Table index order therefore does not recover source case order. Distinct indices reaching one address can preserve evidence of separate bodies fused later; some groups had already fused before index assignment. A shared index/target cannot always distinguish grouped labels from separately fused source bodies.

A nondefault byte index reaching the default address supports an explicit case whose behavior matches default. In a direct table that case is usually indistinguishable from a hole. An unexpectedly low/high range edge can suggest such a hidden case, but keep alternative explanations until the complete dispatch agrees.

Tables were emitted after code with alignment in the bench, pointer table before byte table, and switches in their source order. Verify real function extents, shared storage, and padding before claiming those bytes as part of a diffzilla contribution.

## Body order and merging

In simple measured table switches, surviving case groups appeared in source order and default last regardless of its source position. Fall-through pinned adjoining runs; a table entry into the middle of a run can indicate a fall-through case.

Larger tree-dispatched functions in the inherited notes showed cluster-driven placement and case reorderings that changed little or regressed badly. Sorting all body addresses is therefore a candidate order for a simple switch, not a universal reconstruction rule. Case order can still affect tail/epilogue merging even when it does not determine body placement.

Within the simple bench switches, identical bodies fused toward default when matching default, otherwise later onto earlier. Partial common suffixes remained separate in those tests. Other recorded functions did merge call tails, so do not turn that bench result into a compiler-wide ban on suffix merging.

Two switches can share a physical body across dispatch tables. Which copy survived depended on body size, layout, and source order; the inherited experiments found no reliable general rule. Enumerate both dispatches before reporting a missing case. A fall-through run and a common trailing run can constrain the layout without recovering every deleted duplicate's original position.

## Recover the source

1. Find every indirect dispatch and preceding comparison-tree node. Decode table values and destinations, and verify IDA's switch description against actual bytes.
2. Recover biased ranges, holes, byte indices, pointer targets, peeled pivot cases, and default behavior. Cumulative subtraction ladders encode original values as the sum of the subtracts.
3. Determine whether the function contains one flat sparse switch, nested source dispatches, or consecutive switches. A `cmp K; ja; je` tree plus several tables can implement one flat switch. Compiler tree levels do not establish source nesting.
4. Record labels, behavior, exits, shared targets, and genuine fall-through separately. A range entry targeting default can remain ambiguous; do not invent its source label merely to satisfy the chooser formula.
5. Use body-address order as a trial only where simple-switch evidence supports it. Preserve fall-through adjacency. For a cluster tree, use verified sibling/source order when available and test candidate orders.
6. Compare ordinary bodies, every exit, cleanup count, dispatch form, table bytes/relocations, and post-switch join. A correct table alone does not validate the body set.
7. If the source must duplicate a supported case body to reproduce merging, record why. A fused target alone does not prove separate source bodies rather than grouped labels.
8. Rebuild the whole unit after changing order or shape. Time-box residual cross-switch survivor searches and retain the tested permutations.

## Returns and joins

A body ending in a return epilogue before meaningful post-switch code supports a source return. A branch into a post-switch continuation supports break/shared flow, but optimize with lifetime and tail duplication in mind.

When the switch is the last operation, per-case `return(K)` and `result = K; break;` followed by `return(result)` compiled identically in the bench. The bytes cannot choose that spelling; use local style and available source evidence.

A join physically in the middle of a function can be compiler placement. Avoid synthetic source nesting or goto chains solely to place it there. Source case order, helper boundaries, labels, return materialization, and per-file options remain hypotheses to test.

## Low-value experiments

In the recorded bench, moving default, reordering labels within one label group, and replacing function-tail break/return forms did not change the relevant code. An earlier switch wholly overwritten by a later one could disappear.

Those are scoped measurements. They do not justify deleting dead-looking source or repeated switches without verifying effects, calls, and debug/configuration branches.
