---
name: responsive-content-delivery-check
description: Verify a website on phone and desktop sizes with real taps, scrolls, reloads and downloads before announcing delivery.
---

# Responsive Content Delivery Check

## Design for phone and desktop from the start

- Treat phone and desktop as two delivery targets from the first layout, not as a desktop build with a phone patch added after the user complains.

- Keep tap targets at least about 44 pixels, respect safe areas, and keep the current view or tab reachable without hunting through an off-screen strip.

- Serve thumbnails with lazy loading in lists and galleries, and load the full-size image only when the user opens it, so a large collection does not burn phone data and time on first paint.

- Give touch users visible controls for the core actions, and never rely on hover to reveal the only way forward.

- Keep gestures scoped to the element that needs them, such as a drag handle, so a photo, canvas or map does not swallow the scroll for the whole page.

- Label every button and clickable building, card or icon with the outcome it produces, in the control itself or its panel heading, so a first-time user can tell what will happen before tapping rather than guessing from a name or picture.

## Test both sizes by using the page

- Render every page or view at a phone size around 390 by 844 in touch mode and at a desktop width, and screenshot each one rather than judging from the stylesheet.

- Tap and scroll the core interactions at phone size, covering page scroll over images and canvases, opening an item, search, paging, and any drag, pinch or swipe the view promises.

- Check each screenshot for horizontal overflow, titles squeezed into vertical strips, clipped long text, overlapping labels, markers too small or crowded to tap, and portrait cropping of wide scenes such as maps or 3D views.

- Enumerate every clickable object the page presents at each size, including cards, rows, buildings, icons and scene objects that do not look like buttons, and click each one to confirm its panel, detail view or action actually opens, exercising its download, copy and open-result controls, since a page that renders can still hide objects that do not open and results the user cannot retrieve, and a visitor finding them means the delivery check sampled instead of covering.

- Screenshot the page in its populated state, with existing panels, tables and lists filled and open, whenever a new control or overlay is added, and check the new element against every existing fixed element for overlap at both sizes, since a control that fits an empty page can land on top of a full task table.

- Reload the page after each fix and after deploying, then repeat the core interaction, since a repair that works in the already loaded page can still break the whole view on refresh.

- Repeat the core action at least twice in the same session without reloading, such as submitting a second task, opening a second item or running a second search, since single-use tokens, stale state and leftover panels often pass the first attempt and fail the second.

- Open and close each panel, modal and detail view in sequence and confirm the previous one closes or is replaced, checking screenshots for stacked panels, duplicated scene objects and controls from an earlier state showing through.

- Read the result content itself and confirm it matches the item and request that produced it, with no reasoning traces, debug text, login errors or placeholder copy presented as a finished result.

- Fix what the phone pass finds and retest that view, since a layout that merely fits the width can still be unusable to touch.

- State plainly what the test environment could not prove, such as external map tiles, device fonts or real-device behaviour, and ask the user to open it on their phone for those parts instead of claiming they passed.

## Pair content by identity, never by timing

- Pair every caption, title or record with its image or file through an explicit stable identifier or mapping table, and never infer the pairing from upload order or from timestamps being close together, since batch uploads scramble both.

- Save the verified mapping where the build reads it, so a rebuild cannot silently re-derive pairings from order or time and reintroduce the mismatch.

- Audit the full set before publishing, covering the total count, duplicates, missing items, and foreign or private items that wandered into a public set, and hold anything that does not belong out of the published set, deleting it only with the user's approval.

- Verify pairings visually when the mapping was ever inferred or the set is large, enlarging similar items to read their distinguishing labels and features rather than trusting filenames.

- Disclose near-duplicate items whose captions are almost identical and cannot be told apart with certainty, and pair those by best composition instead of claiming an exact match.

## Announce only what was verified

- Treat a successful deploy or a page returning success as proof the files arrived, not as proof the page works or the content is paired correctly.

- Push the change to the project repository before deploying when the project has one, or in the same turn after an emergency deploy, and report the commit, since deploying straight to the host skips version control and leaves the live build with no recorded source to roll back to or rebuild from.

- Read the live result back after deploying, allowing for cache showing the old version, and confirm the new thumbnails, controls or pairings are what actually loads.

- Put the post-deploy recheck into the delivery pipeline where one exists, running an automated smoke pass against the live address at phone and desktop sizes that asserts a content or version marker from the new build, exercises the core action twice, and fails on console errors, since a successful status code alone proves neither the new version nor a working page.

- Give that pipeline a concurrency guard that cancels a superseded run for the same branch and a timeout on each job, so rapid successive deploys cannot queue stale builds or burn the free allowance while an old run finishes.

- Carry this checklist into any delegated build brief, naming both sizes, every clickable object to open, the interactions to exercise twice, the repository push and commit to report, the post-deploy smoke pass, the pairing rule and the exclusions, so a builder cannot deliver a desktop-only, unclickable, unversioned or mispaired result.

- Label simulated behaviour as simulated in the delivery message itself, covering rule-based agents, template progress and mock execution, and state plainly whether an action the user takes there really runs work outside the page or only animates it, plus how long real pickup takes when it is not immediate.

- Verify the entry point the user will actually use, such as a portal or index card linking to the new page, and open the page through that link rather than only through its direct address.

- Report the sizes tested, the interactions exercised, the content audit result and anything left unverified in the same message that presents the site.
