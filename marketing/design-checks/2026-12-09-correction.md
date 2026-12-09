# Design/content correction — 2026-12-09

Triggered by Ala's direct feedback (relayed via coordinator), outside the normal Post Design Production cadence (last ran 2026-12-09 04:20 UTC for this same slot, before the clarification arrived).

**Feedback:** "The recent design is stuck on branding. I want to focus on other things. Also, there has been no blog post articles written."

**Actions taken:**

1. **#032 (Dec 13 slot) moved from Branding to Transcription.** New composition (full-bleed photo + bottom scrim), generic AI-generated scene (vidIQ, gpt_image_2_6) — no client photo, so no privacy/branding screening needed. Original Branding build kept on disk at `/mnt/project-files/social-posts/2026-12-13-032-branding/`, not deleted. See `marketing/calendar-2026-11.md` for the full pillar-change rationale, and `/mnt/project-files/social-posts/2026-12-13-032-transcription/copy.md` for the new design's details.
2. **Blog pipeline investigated.** Checked all scheduled triggers in this project (3 pages via `list_triggers`) — confirmed there is no recurring trigger that writes blog articles. The 5 live articles were one-off runs. This is the actual cause of the stall, not a bug; flagged to Ala to decide whether a standing routine should be set up.
3. **Next blog article drafted:** "How to Prepare Recordings for Accurate Transcription" (EN + native Arabic), added to `website/blog-publisher/catalog.json` as `status: "draft"`. Needs Ala's approval before merge/publish, per CLAUDE.md working rules.

Both outputs emailed to Ala and posted in-thread for his approval.
