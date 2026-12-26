# Comparison and correctness

## Know what is being compared

Record the original image identity, saved mapping digest, export identity, reference-object hashes, rebuilt-object hashes, compiler profile, comparison tool version, mode, and options. Verify which object/column is original.

A function comparison does not establish whole-executable layout or data completeness. Objects extracted from an executable reconstruct symbol boundaries and relocations from analysis; they are not the original compiler objects.

## Read the metric's limits

Treat score, code size, instruction count, frame map, coverage, operands, and behavior as separate measurements. A higher fuzzy score can accompany extra instructions, a worse frame, or incorrect behavior.

A displayed 100% can conceal:

- An unpaired or filtered function omitted from the scored population.
- Relocation bytes masked without a correct binding/addend check.
- An incorrect BSS addend where there are no initialized bytes to compare.
- Data differences outside the scored function.
- A misleading function boundary or data symbol interpreted as code.

Verify that the intended symbol is present and paired, and inspect the relevant relocation and data records. Exact unmasked instructions with independently checked operands and dependencies are stronger evidence than a score.

Do not filter away a zero-size reference or duplicate symbol without establishing why it is an extraction artifact. Do not assume old Sun report wrappers or filters exist in this project.

## Relocations, names, and data boundaries

Audit every relocation's physical source field, encoding, width, target identity, signed addend, and observed destination. For an absolute field, read its actual value; for a relative field, reconstruct the destination from the instruction end plus signed displacement.

A symbol-name difference can be a pairing artifact, a different anchor for the same intended address, or a real wrong target. A negative addend can correctly address an earlier element or one-past relationship. Check array starts, preceding objects, terminators, padding, and element size before changing source indexing.

Do not move a data symbol or redefine a bound merely to make a score improve. Correct the mapping only when independent image evidence supports it, preserving the prior observation and rationale.

Read exact decorated names from built object symbol tables after renames, type changes, namespace moves, or ABI changes. Textual substitutions can corrupt mangling backreferences. Keep display names, IDA aliases, native linkage names, and entity IDs distinct. A rename preserves native identity.

After re-exporting or changing symbol pairing, compare the expected symbol set and paired count before interpreting a percentage change. Keep a consistent reference snapshot for source A/B experiments.

## Audit operand-only differences

Same mnemonics with different operands can conceal wrong member offsets, indices, constants, branch targets, boolean sense, widths, or receivers. Use full operands rather than truncated report columns.

Trace the logical values in both builds. A stack offset change may reflect a harmless slot permutation; a member offset change after the logical mapping is resolved may be a real bug. A slot serving different values in disjoint regions is not automatically a conflict.

Follow each differing branch to its actual destination. Confirm the receiver setup before direct and virtual calls: a matching call opcode or vtable slot does not prove the same object.

Read data strides carefully. Loads at row-size intervals suggest a column; row-size-plus-element intervals suggest a diagonal. Verify the layout and intended operation rather than assigning a generic meaning to either.

## Original behavior and tests

Keep shipped defects when confirmed by the original. Do not copy a sibling's conventional behavior over a target's anomalous pointer advance, cast, or dispatch.

Use a differential harness for contained algorithms when dependencies and ABI permit it. Compare return values, destination bytes, untouched sentinels, input consumption, and state, with ordinary and boundary cases. A shared mistake in two reconstructed references is not independent validation.

A harness pass covers the exercised input domain and observables. A build pass proves compilation/linking only. A match pass proves the comparator's measured correspondence only. Record these statuses independently.

Tool-specific comparison settings and diffzilla use are in [the comparison skill](../skills/comparison/SKILL.md).
