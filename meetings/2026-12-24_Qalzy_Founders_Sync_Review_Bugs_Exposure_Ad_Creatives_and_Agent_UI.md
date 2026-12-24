---
type: meeting
title: 'Qalzy Founders Sync: In-App Review Bugs, Camera Exposure Fix, Ad Creative Critique & Agent UI'
date: '2026-12-24'
---

# Qalzy Founders Sync: In-App Review Bugs, Camera Exposure Fix, Ad Creative Critique & Agent UI

**Date:** 2026-12-24 (completed ~18:50 EET / 16:50 UTC; ~17 minutes)  
**Attendees:** [[people/michael-michelis]], [[people/kostas-koukoravas]]  
**Company:** [[companies/qalzy]]  
**Related:** [[people/omar-khokhar]], [[companies/social-paradigm-group]]  
**Raw Transcript:** `transcripts/raw_2026-12-24_Qalzy_Founders_Sync_Review_Bugs_Exposure_Ad_Creatives_and_Agent_UI.md` ("Impromptu Google Meet Meeting")

## Summary
Short Christmas Eve founders sync between [[people/michael-michelis]] and [[people/kostas-koukoravas]] covering four main areas: an AI code audit uncovering severe bugs in the existing in-app review prompt logic (which resets happy users' streaks), camera exposure overfitting and firmware default overexposure issues that Kostas is fixing via a new Automatic/Manual exposure switch, a joint critique of newly delivered Meta ad creatives and stills ahead of a launch in two days, and a live demo of Michael's custom Slack-wrapper AI agent command center UI.

## Key Discussion Points

### 1. AI Audit of Existing In-App Review Logic (Critical Bugs Found)
- **Root Cause of Low Reviews:** [[people/michael-michelis]] had an AI agent perform a full audit of the live app's existing review prompt implementation (following up on Athena's review-generation plan from Dec 23). The audit concluded Qalzy's issue is not merely a weak strategy, but major bugs in the existing implementation that effectively **mute happy, regular users**.
- **24-Hour Streak Reset Bug:** Whenever an active user logs or opens the app again within **less than 24 hours**, the app's streak counter resets to zero. As a result, Qalzy's most active, satisfied users never hit the streak threshold and are never prompted to leave a review.
- **Clarification & Staging Progress:** [[people/kostas-koukoravas]] confirmed this bug sits in the legacy implementation he previously built with George (not Athena's proposed plan). Michael confirmed **Phase 1** of the updated review flow is already deployed on **staging** and he will review it closely before release. Both agreed pushing the review strategy aggressively is a top priority.

### 2. Barcode Recognition Short-Circuit & Camera Exposure Bugs
- **Barcode Stopping Multi-Item Recognition:** While testing a plate with feta and potatoes, [[people/kostas-koukoravas]] noticed that whenever the scale detects a **barcode**, the system halts all other food recognition so the potatoes were ignored. Both recalled adding that logic around June (likely due to an assumed limitation at the time). Kostas noted he will address it in a future pass rather than the current build.
- **Exposure Overfitting & Firmware Default Overexposure:**
  - Kostas discovered the camera exposure calibration was **overfitting to a green surface** because test photos had been taken on a green background.
  - He further discovered that both his own test account and likely the Chinese hardware/QA tester's account had **manual exposure overrides saved**, masking the fact that the **firmware default exposure** actually produces **overexposed** images. Resetting his account to default caused all photos to come out overexposed.
- **Automatic vs. Manual Exposure Switch (In Progress):**
  - Currently, saving manual exposure stores `0` (whereas automatic exposure is neither `0` nor `-2`), and users have **no way to revert from manual back to automatic**.
  - Kostas is building an explicit **Automatic / Manual exposure toggle switch** in the app UX along with the required **backend update** so accounts default cleanly to automatic and can toggle back from manual. Michael is waiting on this build once Kostas finishes his current round of bug fixes.

### 3. Ad Creative Review (Videos & Static Stills)
- **Creative Critique:** Reviewed newly delivered ad videos and static stills (presumably from [[companies/social-paradigm-group|SPG]] ahead of the post-Christmas Q5 push):
  - [[people/michael-michelis]] found the videos very average, questioning the incremental value of recycling the exact same influencer faces and visuals under slightly altered scripts. He also noted the static stills all follow the same repetitive template, flagged low-quality/stock or AI-generated food B-roll (instead of showing Qalzy scale shots), and pointed out 2.2 seconds wasted on a dark shot during the most important scene.
  - [[people/kostas-koukoravas]] agreed the on-screen **font sizes are far too small**, the opening pacing drags (could cut straight to *"It all adds up"*), selected photos are very old, and the creative team seems unaware of Qalzy's large library of newer video assets.
- **Pragmatic Launch Trade-Off:** Because these ads must go live in **two days** (Dec 26) and it is Christmas Eve, requesting new influencers or full video rebuilds would push delivery past New Year's. Agreed to only ask for quick, minor revisions (**larger fonts** and **swapping the weak stock B-roll**) while letting the ads launch and test as-is.
- **Fresh Creator Supply:** Michael noted this is why he focused on securing fresh creator videos this week, mentioning he already forwarded **[[people/omar-khokhar|Dr. Omar Khokhar]]'s** newly delivered videos to the ad team so fresh creative is ready.

### 4. Michael's Custom AI Agent Command Center UI & Hermes Adoption
- [[people/michael-michelis]] demoed a beta side-project UI built with AI to solve Slack's context-loss and thread-management limitations:
  - Acts as a clean wrapper over Slack displaying founders, dedicated specialized AI agents (**video agent**, **coding agent**, **general agent**, and **Athena**), job completion notifications, expandable/pinnable/renamable threads, and a live **Today's metrics dashboard** (Today's revenue, **CPA**, and **ROAS**, turning red when performance dips).
- [[people/kostas-koukoravas]] was strongly impressed and put **setting up Hermes** on his priority list, highlighting the value of **agent-to-agent handoffs** (e.g., a coding agent finishing a feature and handing off directly to a marketing agent to capture app screenshots and prepare a newsletter).

### 5. Logistics & Travel
- [[people/michael-michelis]] confirmed he is traveling tomorrow (**Dec 25**) and arriving tomorrow evening.

## Commitments & Action Items
- [[people/kostas-koukoravas]]:
  - Finish and ship the current app/backend build with the explicit **Automatic / Manual camera exposure toggle switch**, backend revert support, and default firmware overexposure fixes.
  - Fix the barcode-recognition short-circuit bug (which stops non-barcode food detection on mixed plates) in a follow-up iteration.
  - Set up **Hermes** for personal engineering/multi-agent handoff workflows.
- [[people/michael-michelis]]:
  - Inspect and verify **Phase 1 of the review-generation fix on staging** before production rollout.
  - Wait on Kostas's completed build; limit ad creative revision feedback to quick minor tweaks (bigger font sizes, replacing low-quality B-roll) so Q5 ads launch on schedule in 2 days.

## Key Decisions
- **Add Explicit Automatic/Manual Exposure Switch:** Require an explicit UX switch and backend state so accounts default cleanly to automatic exposure and can revert from manual overrides.
- **Do Not Delay Q5 Ad Launch for Major Reshoots:** Keep existing influencer footage in the newly delivered agency videos and limit requested edits to fast fixes (font size, B-roll swap) so ads go live in 2 days rather than slipping past New Year's; supplement with fresh creator videos (e.g., [[people/omar-khokhar]]).
- **Prioritize Bug Fixes & Review Strategy Rollout:** Resolve the legacy <24h streak-reset bug that was suppressing happy-user review prompts and push the review strategy aggressively.

## Verification Notes (ASR Audit)
- Transcript audio was mixed Greek/English with noisy auto-transcription (`"steals"/"στυλς"` = stills; `"πιρόλ"` = B-roll; `"μπαρκκοτ"` = barcode; `"χερμές"` = Hermes; `"εν πάρει"` = empire/setup).
- Line 86 (`"του στείλα και τα άλλα του γιατρού"`) cross-verified against same-day email `1a2a7f5efb6dc2fd`, confirming [[people/omar-khokhar|Dr. Omar Khokhar]] delivered his video on Dec 24 and Michael noted pushing ads on Qalzy's end.
- The creative agency was not explicitly named in the audio (`"αυτοί"`), though Qalzy's active paid-social creative partner is [[companies/social-paradigm-group|SPG]].
- Line 28 mentions a former/previous collaborator named George (`"με τον Γιώργο"`), intentionally not wikilinked to `people/giorgos-antoniou` (who is a social/sports contact, not an app developer).
- Line 44 (`"τις φωτογραφίες της May"`) was noisy ASR and is intentionally not attributed to a named person.
