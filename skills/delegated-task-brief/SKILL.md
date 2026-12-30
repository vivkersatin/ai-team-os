---
name: delegated-task-brief
description: Assemble a complete self-contained brief for each delegated worker and dispatch real work in a visible relay with failover and verification.
---

# Delegated Task Brief

## Assemble the packet before delegating

- Write the brief as if the worker can see nothing else, since a browser task cannot read the conversation, memory or skill files, and a reference to a skill by name gives it none of the skill content.

- Name the exact account or workspace the work lives in and how to recognise it on screen, and tell the worker to stop and report if a different account is signed in instead of working in the wrong one.

- List every item in order with its identifier, its full prompt or input text verbatim, its size or format, its output filename or destination, and any variant rule such as an original plus one changed version per item.

- Mark the items that must not be redone, such as a download-only recovery, beside the item itself rather than in a general note, and give the link or locator that identifies that exact item.

- State the stop condition in observable terms, such as the exact quota or limit message that ends the run, and where to resume next time.

- State what counts as done per item, covering producing or retrieving the output, verification of the result against the request, and what to report back with file references.

- Name where each produced asset will be used and who integrates it, with the destination surface or file, before dispatching, and do not commission speculative assets with no integration step, since generated material that sits unintegrated is inventory the user has to question rather than progress.

## Dispatch real work in a visible relay

- Split suitable public-information work into subtasks for the available workers before doing it yourself, and keep for yourself only the splitting, dispatch, verification, integration and any step that needs private data, an account, payment, deletion or an outward send.

- Chain the subtasks so one worker output becomes the next worker input where the work allows, naming the handoff artifact each step produces and the step that consumes it, since parallel practice tasks do not show or produce collaboration.

- Partition parallel work on the same repository or file set before dispatch, giving each worker its own branch or worktree or a non-overlapping file scope, and verify the merged result yourself, since parallel workers editing the same files overwrite each other silently.

- Give an idle worker a real backlog task matched to its strength, such as code for a coding worker, rather than a translation or connectivity test, and use a small probe only to verify an untested worker before its first real task.

- Report who did what with a link or file reference to each artifact, and name any worker left idle with the reason, such as quota, a block or no suitable task, instead of hiding zero output or presenting a test as work.

- Verify a worker quota or availability from its own source before stopping a queue, continue while the observable stop condition has not occurred, and when a run pauses on an action only the user can take, report that exact action and the resume point instead of leaving the queue silently idle.

- Route by capability before keywords, recording the required output medium as a structured field on the task itself, such as text, code, image, video or audio, and enforcing it with a pre-dispatch guard that blocks a worker unable to produce that medium no matter how the title is worded, since expanding a keyword list only moves the miss to the next phrasing, a title prefix is not a capability check, and a text-only worker assigned an image task will retry and fail its checks instead of producing the image. Reroute at once when a returned output type proves the match wrong.

- Test the router with title variants that drop the usual prefix and use synonyms for the medium, and confirm each variant still lands on a capable worker or is held for classification, before trusting it on a live queue.

- Define a failover chain of capable workers or accounts for each task type in advance, and when one hits quota, a timeout or a capability failure, reroute to the next in the chain without waiting for the user, queueing only when the whole chain is exhausted and then reporting the earliest reset, since one worker stopping must not stop the work while a capable alternative sits idle.

- Log every dispatch in the ledger as it happens with its item, worker and status, and reconcile dispatched, returned and credited counts before reporting totals, investigating any gap instead of presenting totals the user has to catch as incomplete.

- Sweep the board for stale returned or stuck items whenever routing or a worker is repaired, closing with evidence any item already completed elsewhere and reassigning the rest, since a zombie item with old failure comments reads to the user as a current failure long after the loop stopped.

- Probe a scheduled queue's prerequisites itself on each run, covering device reachability, the required app or browser being usable, the signed-in account and remaining quota, and run the queue when they are met rather than asking the user to open or inspect what the probe can detect.

- Treat a queue sitting idle while work and quota remain as a defect to investigate and report with its exact blocker, not as a normal pause the user should have to notice first.

- Diagnose a failing worker layer by layer, separating sign-in or session state, quota, capability and timeout, and verify the repair with a small real task in the same scheduled environment that failed, since fixing sign-in does not prove quota remains and an interactive success does not prove the scheduled run works.

## Check the brief against the questions it would raise

- Read the draft brief asking what a worker with no context would have to guess, and fill every gap covering which account, which items, what text, what size or format, what order, and where outputs go.

- Fetch missing identifiers, prompts or links from the records before delegating, rather than sending the worker to search a history or library that may belong to another account.

- Keep secrets and unrelated personal details out of the brief, passing only what the task needs and letting sign-in use its approved route.

- Send follow-ups to the same task with only what changed, and when a worker asks for missing specifications, supply the whole missing packet at once instead of answering one question per round.

## Verify the returned work item by item

- Match each returned file or result to its item identifier and check it is the item requested, since the newest item in a library is easily mistaken for the one being recovered.

- Record where the run stopped and which items remain, so the next brief starts from the exact resume point without re-deriving it.

- Report any item that was downloaded or produced wrongly and corrected, rather than presenting only the clean final set.

- Self-check each returned result against its acceptance terms before presenting it, rejecting empty output, the wrong medium or language, reasoning traces, login error text and fragments that are not the finished work, then rerun or reroute once with a corrected brief and escalate only when the second attempt also fails.

- Count an asset as done only once it is integrated at its named destination in a usable form, extracting it from any container the worker returned it in, since a produced file nobody has placed does not change the delivered result.

## Example-first briefs

Attach one accepted example of the same kind of deliverable so the worker learns format and quality bar, not content. List unknowns as open questions instead of letting the worker invent them; put the definition of done in the brief.

## Coding dispatch ladder (concept from Ponytail, MIT, DietrichGebert/ponytail)
Before writing code, walk the ladder: does it need to exist → already in the codebase → standard library / platform native → installed dependency → one-liner → minimal implementation. Never cut trust-boundary validation, error handling, security, or accessibility. Leave one small test for non-trivial logic. End the delivery by stating what was skipped and what the risks are.
