---
name: vc6-flow
description: Trace stack accesses, control-flow edges and instruction order after a native VC6 mismatch survives call and binding checks.
---

# Investigate frames and control flow

Use [diagnosis](../vc6-diagnosis/SKILL.md) first. Reject stale or incomplete evidence for the span in question.
If call survival or receiver type differs, start with [inlining](../vc6-inline/SKILL.md). Reassess the frame after testing the call.

## Locals in other slots

If calls agree and stack displacements differ, run `ws slots GAME MODULE FUNCTION --diagnosis PRIOR --worker NAME` first.
Use the prior diagnosis worker for `PRIOR` and the exact decorated name from its `diagnose/evidence.json` field `row.name` for `FUNCTION`.
It replays the slot assignment and shows which locals retail shares, separates or orders differently. Slots follow size,
references and lifetimes, not declaration order. A local separate here but shared in retail is often declared too early.
Read [the rules](https://github.com/OpenTS-Developers/Decomp_Toolkit/blob/main/vc6/diagnostics.md#stack-slot-order-and-reference-counts). Test the natural source it suggests.

## Read the two sides

Run `ws doctor` and `ws toolchain check GAME`. For example, with PowerShell,

~~~powershell
.\ws.cmd diagnose ra2 code/tactical Render@Tactical --worker render
$r = Get-Content -Raw local/workers/ra2/render/diagnose/evidence.json | ConvertFrom-Json
$f = $r.site.flow
$f.first_stack_change | ConvertTo-Json -Depth 6
$f.uncertain_anchor_rows
$f.target.stack | Where-Object { $_.offset -lt 128 }
$f.base.branches | Select-Object -First 4
~~~

Offsets are function-relative bytes. Row indices refer to the raw detail report. Target is retail and base is the ordinary object.
Check the entry sequence, explicit stack adjustments, saved registers, outgoing arguments and earlier calls. Review any gaps and open edges.
A block is identified by its starting offset. The graph follows direct branch targets and fallthrough. It does not resolve a jump table
or enter callees. Examine the actual branch polarity, the condition producer and both successors before inferring an evaluation-order change.

## Test a slot hypothesis

- Compare `entry_relative` for direct accesses to known frame homes. A positive offset may be an incoming parameter. Check calling convention
  and width. A frame-pointer register used for an object is not proof of a stack slot.
- After an uncertain cleanup or dynamic alignment use `anchor_after` and `anchored_offset`. A call starts a new origin. Check that the
  origin instructions correspond, including receiver and cleanup. An unresolved join, index or origin makes cross-path coordinates uncertain.
  Read `uncertain_anchor_rows` even if `first_stack_change` is empty.
- Trace a write back to its input instructions and forward to `reachable_reads`. Check width, other paths, partial overlap, address escapes,
  overwrites, aliasing and every `stopped_at` offset. The walk is bounded to 512 positions per store. A truncated path stays unresolved.
  It only examines direct accesses. Local register writes identify nearby instruction offsets. They cannot establish a full value lifetime,
  source variable, allocator decision or spill. Verify partial-register writes and individual flags manually.
- Compare `adjacent_reorders` for swaps at the same offset. These are encoding observations. Review memory effects, data dependencies and flags.
  For example, a store moved across a test can leave the consuming branch unchanged. `last_eflags_write` may preserve the flag being read.
  A swapped load pair can still change behavior through aliasing or volatile memory. Keep exactness and behavior separate.

## Bind the rebuilt debug information

Use a fresh worker when an apparent home, cleanup or alias remains uncertain. For a game use the same successful diagnosis
worker and the exact native name. For a self-contained standalone fixture select its function by exact linkage, including any
calling convention decoration. The ordinary probe uses about five launches including preprocessing.

~~~powershell
.\ws.cmd frames ra2 code/tactical $r.row.name --diagnosis render --worker homes
.\ws.cmd frames ra2 code/fly '@example@4' --probe local/scratch/example.cpp --worker sample
$f = Get-Content -Raw local/workers/ra2/sample/frames/frames.json | ConvertFrom-Json
$f.procedure.variables
$f.rebuilt.slots | Format-Table offset, base, displacement, entry_relative, status, candidates
$f.rebuilt.ranges
~~~

Require an unchanged object, type server, inputs and independently bound COFF procedure. Reject a stale PDB even when code agrees.
Use frames.json after success. For probes read runs.ordinary and runs.repeat for the object and PDB hashes.
Verify the active type-server signature and age, the two COFF procedure relocations and the auxiliary length.
For an unverified call, a later read at [ESP] can be anchored after the call with no assigned entry displacement.
A repeated `--z7` sidecar is optional on a standalone probe. Check both raw debug observations and the procedure code and bindings
before using it. Equal locations do not prove equal lifetimes. No inferred debug name belongs to retail.

Verify the prologue. A virtual base of zero means entry ESP and −4 can mean an EBP frame. Check realignment and saved registers.
An omitted-frame function can use EBP as a receiver. A direct call can recover an entry-relative coordinate only with independently
verified cleanup on both sides. A local whose address reaches an unknown callee may change through an alias.
Stop the direct store-to-read chain at the first escape, join, overlap or barrier. The wider possible reads are search hints.
Multiple names at a displacement can be reuse. Do not infer a spill, identity or dead store just from that displacement.
Check any alternative in an ordinary private comparison and return to the [matching gate](../matching-gate/SKILL.md).

Report both instruction anchors, the affected value and first clobber or unresolved path. Propose a single discriminating test with a protected
neighbor. Use [compiler state](../vc6-state/SKILL.md) if unchanged source shifts under a different compilation context. Stop at an observation
when the phase responsible is unknown. A register change alone does not justify a source rewrite.

## Swapped stack reloads

Use this when the only difference is two neighbouring loads from the stack. The decorated name comes from `ws compare --unit`.

~~~powershell
.\ws.cmd reloads yr code/planmgr "?AI@PlanMgr@@SIXXZ" --worker loads
~~~

The reloads of one flow edge go in by ascending record number. A record takes the most recently freed number, or a new one when none is free.
Ranges are split in ascending number, so two that both take freed numbers usually come back in reverse. "Split from" is the number of the
original range. Locals get theirs in order of first use, not of declaration: `int index;` alone changes nothing, `int index = 0;` does.

- **The scheduler kept this order**: the allocator decides. Ask which natural source gives the variables, or the constants numbered
  before them, another first use. The same change can move stores elsewhere, so compare the whole function.
- **The scheduler changed it**: the numbers do not explain the final order. Ask the scheduler, as described below.

It explains our order only. Retail's numbers are unknown, and a form that merely flips the pair is not evidence for that source.

## Moved instructions

Use this when the same instructions come in another order inside one block. Find the region first, then ask about the pair:

~~~powershell
.\ws.cmd schedule tibsun code/map "?Ice_Growth_AI@MapClass@@QAE_NXZ" --worker order --find "lea edx"
~~~

~~~powershell
.\ws.cmd schedule tibsun code/map "?Ice_Growth_AI@MapClass@@QAE_NXZ" --worker order --why 2 9 10
~~~

- **Equal priority, the earlier one goes first**: the input order decides, usually the order of statements or declarations. For reloads and
  loads placed before a loop it comes from the allocator. Try the natural orders of the neighbouring lines, not only a swap of the two:
  `Ice_Growth_AI` matched once both lower bounds stood before both upper bounds, while swapping the pair alone made it worse.
- **It may read what it stores**: our source has a store before a load that the compiler could not separate. Retail's order can mean that
  the statement stood elsewhere or that the types do not alias.
- **Steps against steps**: another chain of work depends on the instruction. Look at the chain for a value retail computed or kept elsewhere.
- **Cannot pair, or operands ready later**: a consequence of the instructions beside it. Explain those first.

It explains our order only. Confirm every idea with a compile and compare the whole function.
