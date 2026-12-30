---
name: sacred-essence-muse
description: Two-layer memory governance for an AI assistant: keep the main memory file as one-sentence lines with safety rules and pointers, detail in topic files read on demand, weekly GC that only proposes. Use when the user says organize memory, memory is messy, or run GC.
---

# Sacred Essence — Two-Layer Memory Governance

> Concept adapted from the Sacred Essence approach (original project by nerv00kaworu, MIT);
> this is a rewritten summary, not the original text.

Do not build a parallel memory store. Govern the files the assistant already injects and searches: the main memory file and topic files. Daily logs are the raw record. Nothing is deleted silently; GC only proposes and the user confirms.

## The two layers

- Main layer (e.g. `MEMORY.md`): injected every conversation. One sentence per fact, safety lines, pointers to detail, expiry/review dates on dated items. Cap about 8 KB; long entries get compressed or moved to a topic file.
- Secondary layer (e.g. `memory/topics/<topic>.md`): read on demand via pointers or search. Structure: current state at the top, evidence and safety notes, history conclusions, path index. Cap about 10 KB per file.
- Daily logs: raw narrative, searched only. Do not organize them into a second system.

## Where a new fact goes

- Needed every conversation, or a mistake happens without it: one sentence in the main layer.
- Detail for one topic: the topic file's current-state section, updated in place; the event itself goes in the daily log.
- Dated or pending: main-layer sentence with expiry/review date, detail in the topic file.
- Never create a third copy. A fact lives in one layer plus the daily log.

## Recall

Read the main layer, follow its pointer, read only the topic file's current-state section. Search before reading whole files. Read history sections only when tracing why something changed.

## GC

Weekly. Audit both layers: sizes against caps, expired/closed items, overlong or duplicated entries, safety lines still present, topic files over cap. Propose compression, moves, splits, and removals with current sizes and proposed one-liners. Never edit or delete in the scheduled run; wait for the user's explicit confirmation.

### GC safeguards

- Two-stage expiry: mark an expired entry in place and observe 7 days, then move it to a trash list for another 7 days, and only then propose deletion for user confirmation. Never skip stages. Mark the date and reason; if new facts overturn the mark during observation, cancel it.
- Entry accounting: count entries before and after each GC run; splits and merges must explain every delta. If counts do not reconcile, investigate before delivering.
- New-topic threshold: open a new topic file only after at least 5 entries of the same kind accumulate; cap topics at 12 and merge near-duplicates first. Each topic file states in one line when to read it; if that cannot be said, the topic does not exist.
