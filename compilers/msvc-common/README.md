# Shared compiler findings

Load this pack for any Visual C++ 5 or 6 module, together with the pack of its compiler. VC5 and VC6 are close relatives, so a pattern seen on one is worth
testing on the other. Each entry has a `Seen on:` line ([meaning](../../core.md#where-a-finding-was-seen)).

| Topic | File |
| --- | --- |
| Stack frames, lifetimes, temporaries, RVO, destructors | [frames](patterns-frames.md) |
| Loops, conditions, tails, redundant operations | [control flow](patterns-control-flow.md) |
| Widths, signedness, operand order, x87 and emitted constants | [types and floating point](patterns-types.md) |
| Inlining decisions, pragmas, header effects, parked residuals | [inlining](patterns-inlining.md) |
| Switch dispatch forms, tables and body order | [switches](switches.md) |

The Tiberian Sun observations come chiefly from C2 12.00.8447. A finding that depends on one compiler's internals stays in that compiler's pack.

## Frames and registers

- Frame packing: parameter homes first; a local joins a slot when it fits within twice the slot size and does not interfere; repack at 0x70 raw bytes when a
  parameter home was reused; density sort above 0x80. Seen on: VC5 (Dune 2000; [internals](../vc5/research/internals.md)). Reported for VC6 12.00.8966 by
  Crimson, not reproduced here ([allocation](../vc5/research/crimson-c2/allocation.md#4-sharing-density-sorting-and-parameter-homes)).
- Local temporaries rotate EAX→ECX→EDX through a whole function, starting again in each function. Seen on: VC5 (Dune 2000). Reported for VC6 12.00.8966 by
  Crimson, not reproduced here.
