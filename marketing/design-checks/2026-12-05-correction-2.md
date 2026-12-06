# Post Design Production — 2026-12-05 (second correction: video instead of graphic)

**Module:** Post Design Production. Supersedes both `2026-12-05.md` (branding) and `2026-12-05-correction.md` (Translation document-card) for the Sun 2026-12-06 slot.

## What happened

1. Built a branding graphic for #029 — Ala flagged it as a repeat of #022 "Brand the Space" (Nov 24). Confirmed and withdrawn.
2. Rebuilt as a Translation document-card graphic ("Every Word, Verified") — Ala flagged that too, as a repeat of #019 "Every Word Carries Weight" (Nov 29). Confirmed (same pillar, near-identical headline/device) and withdrawn.
3. Ala then sent real event footage directly (SwissTransfer link with 4 videos, later re-uploaded as `transfer-01a22df4.zip` / `transfer-01a22df4 (1).zip` to project files — both identical by md5) and said "Choose a video to post for Sunday."

## Footage review

All 4 clips are from a real IMF event ("The Macroeconomic Impact of Refugee Flows," Four Seasons Hotel, Amman, 23 Nov 2026), already edited with a Linguative logo watermark and the brand's logo-reveal outro. IMF is `PUBLIC_NAMED` per `client-reference-register.md` (CREF-007), so using this footage is not a client-naming problem.

Picked `علاء 3.mp4` (30.8s) — strongest complete arc: branded stage/podium → interpretation booth → AV equipment → audience → logo outro, with on-screen captions already built in ("Simultaneous interpretation service," "High-quality audio equipment / Wireless microphone / LED screens designed for conferences").

**Found and fixed:** a ~2s segment (~9.7s–11.7s) showed a laptop screen with a fully readable, unrelated email signed by a named real IMF staff member (full name, job title, organization) — a third party's personal work correspondence, not Linguative's content and not relevant to the post. Trimmed that segment out and rejoined the clip (ffmpeg concat, re-encoded H.264/AAC); final video ~28.9s. Verified the cut looks clean.

Pushed to `social-media-assets` branch (`marketing/social-posts/2026-12-06-029-video.mp4`) and verified the raw GitHub URL returns HTTP 200, so it's ready for Metricool's media field once approved.

Full detail: `/mnt/project-files/social-posts/2026-12-06-029-video/copy.md`.

## Status

**BUILT — draft only, awaiting Ala's approval.** Nothing scheduled or published. Both earlier graphic concepts for this slot are withdrawn, not candidates.
