# Data storage and record layout

Load with any data, global/array bound, record layout or padding work. These are workspace-wide policies, not game facts.

## Usage-led storage bounds

Status: workspace policy.

- Infer storage bounds from original IDA uses and the target compiler's layout. Definitive original symbols/source are not a prerequisite, and
  the absence of an authenticated declaration alone is not a reconstruction blocker.
- Do not park otherwise reconstructable globals merely because the exact original C declaration or a standalone sizeof/allocation witness is unavailable.
- Combine original reads/writes, loop and selector domains, initialization, copies, strides, independent neighbours and verified target alignment/layout.
  Choose the most defensible concrete declaration and label its inference/confidence. A producer bound or next-address gap alone need not suffice, but
  use their joint consistency rather than rejecting it automatically. Genuine conflicting alternatives need a decisive targeted check, not a demand
  for PDBs.
- Separate measured spans from inferred declarations and confidence; separate logical count from physical span and natural padding.
- Preserve observed overruns/unchecked selectors and padding interactions. Do not invent safety capacity, add safety slots, duplicate alias backing,
  or invent oversized backing simply to link.
- Cross-check producer limits and neighbour boundaries against independent consumer strides, access widths and compiler alignment.

## Natural layout padding

Status: workspace policy; the layout checks were seen on VC5 (Dune 2000).

- Remove byte arrays that sit in natural alignment gaps (for example two bytes after adjacent BYTE latches, three bytes after a BYTE before a DWORD)
  within the current owner pass when implicit padding preserves layout and observable byte behavior. Do not defer them to a later padding pass or keep
  them as opaque members only because the record is serialized: whole-record copying can include compiler padding.
- Check original accesses, initialization and copies. Verify size, alignment and offsets with the module's compiler and flags.
  Keep genuine accessed unknown fields explicit.
  Do not alter packing, serialized extents or byte initialization to simplify a declaration.
- Test whether provisional byte/int unions are really `char`/`unsigned char` objects whose occasional oversized integer accesses touch padding (possibly
  original undefined behavior). A DWORD access, four-byte span or generic UI descriptor does not by itself prove an int/union declaration.
  Separate logical type/size from physical storage and padding; trace accesses, signedness, serialization, initial values and generic consumers; test
  evidenced narrow-plus-wide accesses with the target compiler. Preserve confirmed original overreads/stores rather than substituting safer wider objects.
  Do not narrow every union automatically: genuine overlapping interpretations and unresolved declarations still need evidence.

## Data-object order tolerance

Status: workspace policy.

A game profile may opt out and match data order exactly (Dune 2000 does); its own convention then applies.

- Different ordering of separate data objects within the same section/module is accepted. Do not reorder source definitions or spend compiler
  probes chasing it, and do not treat it alone as a data-match blocker. Keep order observations informational.
- Still required: storage/section and writability, module ownership, sizes, contents or BSS geometry, linkage/binding and semantic reference anchors.
  The tolerance does not cover internal record offsets, array-element order, initializer effects or pointer identities.
