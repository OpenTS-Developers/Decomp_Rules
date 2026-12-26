---
name: enum-recovery
description: Load when introducing or auditing an enum, state/order/mode domain, bit-flag mask set or suspected C++ bitfield.
---

# Enum, flag and bitfield recovery

Status: project policy, first applied to Dune; it applies to every game unless its profile says otherwise.

## When to add an enum

Recover the original numeric values for evidenced state, order, mode and flag domains. Follow the game's rules for explicit initializers.
Audit the domains during owner passes and add missing evidenced enums and masks. Apply diagnostic and serialized names before the game's naming defaults.

Keep enum meanings separate from numeric coincidences (see [analysis](../../core/analysis.md#recover-types-and-signatures)).

## Storage and ABI

- Preserve byte/word storage, signedness and ABI. An enum type must not replace a narrow field or parameter merely to name its constants;
  keep the narrow type and use the enum constants with it.
- Leave unproved values and type names provisional. Distinguish inferred names from documented ones.

## Names

- Reserve a `k` prefix for genuine limits and constants. Do not use it as a default prefix for enum members.
- Reuse the game's evidenced enum-family spellings where they are supported (see the game's naming guide). Keep other domain names
  descriptive and provisional. Do not invent a universal prefix.

## Bit-flag masks

- Use bit-flag enums for evidenced masks. Group mask constants only within their proved storage domain, use explicit hexadecimal masks and
  keep unknown bits. Preserve the narrow storage of the mask.
- Do not guess flag meanings.

## Combinable masks or C++ bitfields

Check whether flag usage reflects combinable masks or packed C++ bitfields such as `int x : 1`. Distinguish bit usage from declaration evidence:
check the original widths, masks, shifts and read-modify-write sequences, signedness, allocation units, serialization and the checked compiler's
layout. A signed one-bit `int` field stores 0 and −1, not 0 and 1.

Do not introduce C++ bitfields or packing changes. Record evidence that suggests a bitfield declaration as a finding (for the maintainers to decide),
and keep explicit masks on the measured storage.
