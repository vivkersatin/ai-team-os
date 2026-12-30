---
name: free-tier-provisioning-check
description: Verify a free service at its actual creation gate, including card and verification demands, before promising a no-cost setup or building on it.
---

# Free Tier Provisioning Check

## Verify at the creation gate, not the marketing page

- Treat a pricing page, help article or search result as a claim to test, not as proof that a free resource can be created today.

- Walk the real signup and creation flow as far as the user authorized, and stop at the first card, purchase, paid-plan or identity gate that the user did not approve.

- Say a service needs no card only after the creation step itself accepts the free resource without one, and otherwise say that the no-card claim is still unverified.

- Check each gate separately, covering payment card, phone or identity verification, region, account age, invite or waitlist, and any trial that converts to a paid plan.

- Read the current limits in the account dashboard where they differ from public pages, and trust the dashboard gate over the older or more generous claim.

## Check that free still fits the job

- Compare the free quota with the actual workload, covering compute type, memory, disk, bandwidth, request or hour allowance, and whether a CPU-only tier can finish the job in a usable time.

- Check how the resource behaves between uses, covering idle pause, session length, restart interval, persistent storage, wake-up behaviour and whether a public address or port stays available.

- Distinguish a persistent service from a notebook or temporary session, and do not promise a standing page or endpoint on a tier that only runs while a session is open.

- Look for the spending brake before building, covering overage charges, automatic upgrades, usage caps the user can set, and what happens when the free allowance runs out.

- Run one small real task on the created resource before building the full setup around it, so install size, speed and wake-up behaviour are measured rather than assumed.

## Report and switch routes honestly

- Report the exact gate that blocked creation, what account or resource was and was not created, and confirm plainly whether any card was added or payment made.

- Compare any replacement route on the same gates and limits before recommending it, instead of presenting the next free claim with the same confidence as the one that just failed.

- Stop switching routes as soon as the user says to stop, and leave a clear resume point naming the unfinished step and the scripts or settings already prepared.

- Keep the user's cost boundary in every delegated brief, naming the free tier, the forbidden gates and the instruction to stop and ask rather than pass a gate to keep moving.
