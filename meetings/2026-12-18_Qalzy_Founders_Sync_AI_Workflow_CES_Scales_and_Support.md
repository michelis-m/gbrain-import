---
type: meeting
title: >-
  Qalzy Founders Sync: AI Engineering Workflow, CES Scales, Support & App
  Release
date: '2026-12-18'
---

# Qalzy Founders Sync: AI Engineering Workflow, CES Scales, Support & App Release

**Date:** 2026-12-18 (completed ~14:31 EET / 12:31 UTC)  
**Attendees:** [[people/michael-michelis]], [[people/kostas-koukoravas]]  
**Raw Transcript:** `transcripts/raw_2026-12-18_Qalzy_Founders_Sync_AI_Workflow_CES_Scales_and_Support.md` ("Impromptu Google Meet Meeting")

## Summary
First founders catch-up following [[people/kostas-koukoravas]]'s return from India. Covered Michael's new Slack-driven Hermes + Gemini Neon engineering workflow (Recipes, Adaptive TDEE, Recipe Sharing, Voice Log), Athena customer support agent deployment on AWS EC2, Intelistyle Threebyone onboarding and AI vetting vs [[people/john-karunungan]], CES 2027 scale shipment sizing (12 units via Redo), default SKU color switch, CRO/AB test direction, and Redo Support vs Intercom/Fin.

## Key Discussion Points

### 1. AI Engineering Workflow (Hermes + Gemini Neon via Slack)
- [[people/michael-michelis]] demonstrated his local Hermes + Gemini Neon workflow operated entirely through Slack channels, running parallel agents across repos with embeddings, branches, PRs, targeted tests, Xcode simulator screenshots, and local HTML prototypes before pushing to Figma via Figma MCP.
- Features built/scoped via this workflow: **Recipes**, **Adaptive TDEE** (inspired by MacroFactor and user comments), **Recipe Sharing** (linking with Facebook group strategy), and **Voice Log** (ready for release; deployed `app.qalzy.com` on Vercel).
- [[people/kostas-koukoravas]] wants to replicate the local Hermes setup on his machine and review the HealthKit double-entry and delete bug fix (confirming whether it is iOS-specific and whether delete was also fixed).
- Discussed expanding Voice Log to be more efficient during meal/food edits, not only new food entry.

### 2. Customer Support Automation (Athena on AWS EC2) & Redo Support
- Athena runs on an isolated AWS EC2 instance with restricted access (Redo, Shopify, Portless) so it stays online through local power/internet cuts and remains isolated from sensitive files.
- [[people/michael-michelis]] recommended muting the Slack customer support channel and only monitoring `@` tags/threads to avoid notification overload.
- [[people/kostas-koukoravas]] suggested giving the AI agent its own dedicated email address (e.g., repurposing a warmed-up `kostas@qalzy.us` / `qalzy.co` inbox or creating a dedicated `support` address) so founders can immediately distinguish AI-handled vs human-handled threads.
- Explored replacing Intercom/Fin with **Redo Support** (currently free; Facebook already connected in 5 minutes). However, both Michael and Kostas hit an authorization/permissions error ("not authorized / speak with admin") when attempting to connect `info@qalzy.com` email in Redo Support. Discussed running in parallel until Fin expires or vibe-coding a lightweight internal support interface if needed.

### 3. Intelistyle: Threebyone (Rolla's AU) & AI Vetting
- Michael's AI agent fully onboarded **Threebyone** on its own instance and sent designs.
- Discussed using AI to vet outfits/recommendations instead of relying on [[people/john-karunungan]] (testing AI vetting against John's output for a blind comparison, noting AI costs would be far lower than John's fee). Kostas noted they need to decide on John's role in the new year.

### 4. CES 2027 Demo Scales & Outbound Calling
- **8 units** have already been promised/committed to press and creators at CES; **19 units** are currently available in stock at Redo.
- Decided to ship **12 Qalzy scales** from Redo to the Las Vegas hotel for CES 2027 (keeping buffer for walk-up press/creators, with the option to ship additional units later via Redo).
- Michael noted his AI phone calling tool (Twilio) currently works for Greece but is failing on US outbound calls and needs troubleshooting.

### 5. Product, CRO & Financial Modeling
- **Default Scale Color:** Black inventory got ahead after making it default; agreed to switch the default back to white/adjust color balance.
- **AB Test & Onboarding:** Current AB test looks inconclusive and can be closed. Kostas proposed testing a "what's included with the free app" breakdown ("Every scale includes X, Y, Z") and changing the confusing **"pairing"** terminology in setup so users do not assume magical Bluetooth pairing. Kostas was not convinced about making the scale work without the app (raised earlier via email).
- **Financial Modeling:** Kostas flagged the need to build a quick financial/cash-flow model given ongoing accessory, inventory, and operational payments.

## Commitments & Action Items
- [[people/michael-michelis]]:
  - Arrange shipment of **12 Qalzy scales** via Redo to the Las Vegas hotel for CES 2027 (Order #4279 placed later on Dec 18).
  - Switch default scale color balance (white vs black).
  - Troubleshoot US outbound calling issue on Twilio.
  - Set up a dedicated email address for the AI support/outreach agent (or repurpose warmed-up address).
  - Check whether the HealthKit delete bug was fixed alongside the double-entry fix.
  - Place creators to review in the `creators` tab and flag the 2 pending payments for Kostas.
- [[people/kostas-koukoravas]]:
  - Review the app and release the approved version; review Voice Log for release.
  - Review the `creators` tab and process the **2 pending creator/vendor payments** (Alejandro Gimenez and second invoice, completed later on Dec 18).
  - Check Redo Support admin permissions / email onboarding for `info@qalzy.com`.
  - Set up Hermes locally on his machine.
  - Run a quick cash-flow / financial model.

## Key Decisions
- **CES 2027 Scale Allocation:** Ship **12 scales** from Redo's Salt Lake City warehouse to the Las Vegas hotel.
- **Support Channel Hygiene:** Mute general support Slack notifications and act only on tagged escalations; plan to separate AI agent email identity from Michael's personal email.
- **App Release:** Voice Log is tested and ready for release.
- **Intelistyle Vetting Test:** Run an AI vs [[people/john-karunungan]] comparison on Threebyone recommendations before deciding on 2027 staffing.
