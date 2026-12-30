---
name: approved-sample-fidelity
description: Carry an approved sample or mockup into the formal build without dropping its presentation, mechanism or preserved data.
---

# Approved Sample Fidelity

## Treat approval as covering the whole sample

- Read the user's approval as covering the sample as a whole, including its presentation layer, its mechanism and any data it preserves, unless the user names a part to drop or change.

- Write down the approved parts before building, in three groups covering how it looks and is laid out, how it behaves, and what existing data or state must carry over unchanged.

- Name the parts of the old version the sample replaces, such as an old shell, layout or rendering mode, so the formal build does not quietly keep them under a new surface.

- Ask one question before building when it is unclear whether a visible trait of the sample is part of what was approved or only decoration, instead of deciding it is decoration.

## Build the formal version from the sample

- Start the formal build from the sample's presentation and mechanism together, rather than adding the new mechanism into the old version and restyling it to resemble the sample.

- Keep borrowing a colour, texture or theme distinct from adopting the sample, and do not report the sample as adopted when only its surface styling was borrowed.

- Preserve the listed data and state through the move, and keep a recoverable copy of the prior version until the user confirms the formal version.

- Carry the same approved-parts list into any delegated build brief, so a builder working from the brief cannot deliver only the mechanism or only the look.

## Verify against the sample before announcing

- Compare the finished build with the approved sample item by item across presentation, mechanism and preserved data, using the actual rendered result at the size the user will use it.

- Fix every mismatch found in that comparison before announcing completion, and do not stack new features on a version the user has not yet confirmed matches the sample.

- Report any part that could not be carried over, and what replaced it, in the same message that presents the result, rather than leaving the user to spot the gap.

- Ask the user to confirm the match when the sample was theirs to judge, and treat their correction as reopening the same build rather than as a new request.
