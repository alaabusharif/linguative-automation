# Weekly Marketing Review — 2026-12-27

Routine item 5 of the ChatGPT→Claude handoff (issue #158). Ran Sundays.
Checked Metricool and HubSpot directly in this session (the
`marketing-operations` subagent has no Metricool/GSC/GA4/HubSpot access
regardless of connector sign-in state, so none of that was delegated).

**Note:** the prior review on file is `2026-12-13-weekly-review.md` —
no `2026-12-20-weekly-review.md` exists in the repo or in any open PR.
This looks like a missed week rather than a "nothing to report" run.
Flagging for Ala; not backfilling it here since this report only
covers the current week with verified live data.

## Publication reliability (Metricool, brand 7076337, Asia/Riyadh)

Verified by provider status/ID, not inferred from the calendar doc:

| Post | Pillar | Date | Status |
|---|---|---|---|
| #035 | Dubbing & Voice-over | Sun Dec 20 | PUBLISHED — IG `DhKUjyUlBDa`, FB `1511952984373574`, LinkedIn `urn:li:share:7540310811039379456`, GBP live |
| #036 | Editing & Proofreading | Tue Dec 22 | PUBLISHED — IG `DhPeNolJfH8`, FB `1514163710819168`, LinkedIn `urn:li:share:7541035521729445889`, GBP live |
| #038 | AV-equipment/crew-readiness | Thu Dec 24 | PUBLISHED — IG `DhUn217n-Dv`, FB `1516388507263355`, LinkedIn `urn:li:share:7541760281853501440`, GBP live |
| #039 | Hybrid Meeting Setup | Sun Dec 27 | PENDING — scheduled 10:00 today, `autoPublish:true`, not yet due at check time |

All three published posts this week match their `copy.md` files
exactly (pillar, caption, platforms). No scheduling failures.

## Performance (Metricool evolution metrics, Dec 20–27)

This is a very small account — read the absolute numbers accordingly,
not as a mature-channel benchmark:

- **Instagram:** followers 8→9 over the week (+1 net). Each of the 3
  feed posts this week shows 1 interaction and single-digit reach
  (1–6) in Metricool's evolution data — consistent with a small,
  early-stage following, not a reporting gap.
- **Facebook:** followers 507→508 (+1 net). Each of the 3 feed posts
  shows 3 interactions, consistent across all three.
- No reels/stories published this week (static-image posts only, per
  the current build pipeline — see `marketing/design-checks/`).

Engagement is flat and low in absolute terms. Not flagging this as a
problem on its own (the account is still small and this is descriptive,
not a strategy call), but noting it as a factual observation for Ala
and for the marketing-manager agent to weigh.

## Search Console / GA4

**Could not verify — HarborRank's `list_projects` call returned a tool
schema error this run** (not a "no data" result, a genuine call
failure). Not guessing at GSC/GA4 numbers. Will retry next run; if it
recurs, worth a direct check of the HarborRank connector.

## HubSpot — qualified pipeline (factual snapshot only)

Deals modified since Dec 20, by stage: New — 2, Proposal Drafted — 14,
Submitted — 2. This is a pipeline-state snapshot, not a sales analysis
— Sales & BD Operations owns the narrative (wins/losses, objections,
what's moving) in the daily `marketing/sales-reports/` series. The
most recent daily sales reports (Dec 19–26) are in open, unmerged PRs
(#207, #209, #213, #217 and others) — not yet in `main` at the time of
this check.

## Website status

`linguative.net` responding (200, ~0.35s). `/insights/` redirects
(301) as expected (trailing-slash/locale routing), not an error.
Rebuild still pending per the standing "website is due for a rebuild"
note in CLAUDE.md — no new status to report there.

## Design/content pipeline

#040 (Photography/Videography/Video Production, Tue Dec 29) is built
and awaiting Ala's pick between two concepts, sent 2026-12-26 — see
`marketing/design-checks/2026-12-26.md` (PR #215, open). Not a
blocker, just not yet actioned by Ala.

## Notes for Ala (not strategy decisions — flagging only)

1. No weekly review exists for Dec 20 — worth knowing it was missed.
2. Social engagement remains very low in absolute terms (single-digit
   interactions per post) — this is descriptive, not a recommendation;
   any strategy response belongs in `marketing/strategy.md`, not this
   file.
3. GSC/GA4 check failed this run (tool error, not absence of data) —
   flagging in case it needs attention on the HarborRank side.

## Status: PARITY_PASS
