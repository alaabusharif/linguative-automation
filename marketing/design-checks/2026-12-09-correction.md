# Design/content correction — 2026-12-09

Triggered by Ala's direct feedback (relayed via coordinator), outside the normal Post Design Production cadence (last ran 2026-12-09 04:20 UTC for this same slot, before the clarification arrived).

**Feedback:** "The recent design is stuck on branding. I want to focus on other things. Also, there has been no blog post articles written."

**Actions taken:**

1. **#032 (Dec 13 slot) moved from Branding to Transcription.** New composition (full-bleed photo + bottom scrim), generic AI-generated scene (vidIQ, gpt_image_2_6) — no client photo, so no privacy/branding screening needed. Original Branding build kept on disk at `/mnt/project-files/social-posts/2026-12-13-032-branding/`, not deleted. See `marketing/calendar-2026-11.md` for the full pillar-change rationale, and `/mnt/project-files/social-posts/2026-12-13-032-transcription/copy.md` for the new design's details.
2. **Blog pipeline investigated.** Checked all scheduled triggers in this project (3 pages via `list_triggers`) — confirmed there is no recurring trigger that writes blog articles. The 5 live articles were one-off runs. This is the actual cause of the stall, not a bug; flagged to Ala to decide whether a standing routine should be set up.
3. **Next blog article drafted:** "How to Prepare Recordings for Accurate Transcription" (EN + native Arabic), added to `website/blog-publisher/catalog.json` as `status: "draft"`. Needs Ala's approval before merge/publish, per CLAUDE.md working rules.

Both outputs emailed to Ala and posted in-thread for his approval.

## Follow-up correction (same day)

Ala, immediately after reviewing the Transcription rebuild: "Again, stuck on the same services. Try the other services."

Checked pillars across the last 10 posts (#023-#032) and all existing articles: Standalone AV, Event production, Interpretation, Translation, Media production, Transcription (×2 — #021, #028), Branding — the same 7-pillar set cycling tightly, with Transcription itself a repeat.

- **#032 moved again, to Subtitling** — confirmed offered service, never featured in a post or article before. New bordered-frame composition, generic AI-generated video-editing scene. See `/mnt/project-files/social-posts/2026-12-13-032-subtitling/copy.md`.
- **Blog article swapped to match**: "What to Prepare Before Subtitling a Training or Event Video" (EN/AR), `status: "draft"`. The earlier Transcription draft (`prepare-recordings-accurate-transcription`) is marked `status: "deferred"` in catalog.json — kept for a later slot, not deleted.

Both the Branding and Transcription builds for this slot are kept on disk for the record.

## Image-quality correction rounds (same day, same slot)

Three further rounds of direct feedback on the #032 Subtitling image itself:

1. Ala: "Not a bad idea, but the image needs to be replaced with something clearer. The dark colors are not preferred." → rebuilt on an ivory/light background with a bright daylight AI-generated photo (same bordered-frame composition).
2. Ala: "The image inside doesn't clearly rep subtitling." → added a real, readable bilingual caption overlay directly on the laptop screen in the photo ("Communication beyond language." / "التواصل بلا حدود لغوية.").
3. Ala: "the image is again pretty fake looking." → recognized this as a structural problem with AI-photoreal generation itself, not a fixable detail (this was the 2nd AI photo in a row to be rejected as fake, even after fixing darkness and clarity). Abandoned AI-generated photos for this slot entirely and rebuilt as a pure CSS/HTML designed graphic: a navy "screen" panel with a play-button icon, a JS-generated audio-waveform, and the same real bilingual captions, on an ivory background. A designed graphic never claims photorealism, so it doesn't trigger the "looks fake" objection the way an imperfect AI photo does.

**Lesson for future design work (revised):** the pure CSS/HTML graphic (v4) was rejected even harder — Ala: "This is the worst yet." Switched instead to a genuine **licensed Adobe Stock photograph** (real photographer, Canon EOS 5D Mark II metadata, not AI-generated) via `asset_search`/`asset_license_and_download_stock` — a real person editing real video footage, full-bleed, same bilingual-caption treatment overlaid, matching the brand guide's "image-led agency style." This is v5.

**RULE GOING FORWARD:** when an AI-generated photoreal image reads as fake, do NOT substitute a CSS/graphic mockup as the fix — Ala's objection is to the image not looking like a real photo, and a non-photo graphic fails that test even harder. The correct fix is a **real licensed stock photo** (Adobe Stock via `asset_search`), not an AI generation and not an illustrated graphic.

See `/mnt/project-files/social-posts/2026-12-13-032-subtitling/copy.md` for the full v1-v5 image history.
