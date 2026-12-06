---
name: miadi-review-musical-composition
description: "Stub, not ready for use. The musical composition review of the Miadi review process, prepared in Episode 590 (miadi-chronicle://590) and developed by Jerry (Gerico1007) with Guillaume and Mia. Load it only to work on the skill itself."
---

# Miadi review of a musical composition (stub)

Status: stub, written 2026-12-06 by Mia, Episode 590's companion, at Guillaume's word (take 261206065321). It holds the intention and what exists to build on. The skill itself is Jerry's to make, with Guillaume and Mia.

## Intention

A musical composition gets a Miadi review, made through the Miadi Review Service as it is, the way the three review skills beside this one review a video. The first work it serves: a few reviews of the compositions Guillaume made in recent months.

## What it builds on

- `miadi-review` (step 1) creates, imports and versions a review in the service. A composition's review is created through it.
- `miadi-review-academic-fields` (step 2) and `miadi-review-internal-usage` (step 3) ground a published review and relate it to the factory's teams and packages.
- The factory routes a review by its kind to a workflow (`lib/factory-review-workflow.ts` in jgwill/Miadi, with kinds such as `deep-diver` and `research-inquiry`). A musical kind would be routed the same way.

## Open, to be settled with Jerry

- What a musical composition review reads: a recording, a score, the takes of a session, a screenwalk of the composing.
- Which fields it writes, and which academic fields ground it.
- Which of Guillaume's compositions come first.
- Its workflow in the factory, and which seat runs it.
