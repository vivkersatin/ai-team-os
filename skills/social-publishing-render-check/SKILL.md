---
name: social-publishing-render-check
description: Check rendered text, cross-platform timing, duplicate state and native AI label state of a published post against the approved copy.
---

# Social Publishing Render Check

## Correction to Social Publishing

- Apply this check whenever a post is published or scheduled under the base skill, including scheduled and delegated posting runs where the user approved the copy in advance.

- Check the posting record for that platform before drafting, and when it shows the first hashtag rendering without its #, treat the copy shape as a hard gate rather than an experiment. Put a sacrificial tag the user is content to see as the topic label first, keep every hashtag that must stay a hashtag after it, and do not publish with a required hashtag in first position. This shape is verified on Threads, where the first tag becomes the topic label without its # and the later tags keep theirs, so use it as the default there rather than retesting it.

- Do not substitute a different experiment, such as changing the first hashtag's language or casing, for the topic-first shape.

- Check the final copy token by token before publishing, confirming every hashtag in the submitted copy begins with its # character and that every required hashtag sits after the sacrificial first tag, since a dropped # turns it into plain text.

- Read the published post back as the platform renders it and compare it with the approved copy, rather than treating a successful publish result as proof the text survived intact.

- Name any rendering defect found in that read-back, such as a required hashtag without its #, a broken link or a truncated caption, in the same report that announces the post, with its link and state.

- Record the defect in the posting record for that run with the exact copy submitted beside the rendered copy, and when the submitted copy was correct but the rendering dropped a character, treat it as platform rendering rather than a copy error, since rechecking the same copy shape cannot prevent it.

- Keep each destination on its own timing when the user has asked for posts to be staggered across platforms, and report the actual publish time per destination so a same-minute batch is visible rather than hidden.

- Treat the agreed stagger as a minimum interval enforced at publish time. Compute and persist the earliest allowed publish time for each remaining destination from the previous destination's actual publish time, compare the clock against that target immediately before publishing, and wait again or reschedule when it has not been reached, since a sleep or wait call returning early is not proof the interval elapsed and publishing to catch up collapses the stagger to a minute.

- Treat a platform native AI label as separate from a caption disclosure for photorealistic AI media, checking before publishing whether the posting route can set it, preserving the original file without transcoding or cropping that would strip provenance signals, and recording the label as pending confirmation when the route cannot set or verify it rather than reporting it as labelled.

- Distinguish submitted, pending review and live in the report, reading the destination list back to confirm which state the post is in, and never announce a pending or unconfirmed post as published. When an approval step is lost, such as to a restart, check the destination before retrying so the retry cannot double-post, and disclose the gap in the same report.

- Treat a post not found on one timeline or search surface as unconfirmed rather than absent, since indexing and timeline views lag, and check a second surface such as the profile, the group, an exact-phrase search, the scheduled queue or the posting log before deciding it never went out.

- Hold an unconfirmed post without resending or counting it, and resend only on positive evidence the original submission never happened or with the user accepting the duplicate risk, since a resend on a lookup miss creates the duplicate it was meant to prevent.

- When a duplicate is found, keep the original scheduled copy, remove the resend where the user authorises removal, verify only one copy remains, and correct the counts so the duplicate is never reported as extra output.
