---
type: meeting
title: 'Qalzy Founders Sync: Firmware, Cashflow Plan, Backend Security & Strategy'
date: '2026-12-21'
---

# Qalzy Founders Sync: Firmware, Cashflow Plan, Backend Security & Strategy

**Date:** 2026-12-21 (completed ~20:12 EET / 18:12 UTC)  
**Attendees:** [[people/kostas-koukoravas]], [[people/michael-michelis]]  
**Raw Transcript:** `transcripts/raw_2026-12-21_Qalzy_Founders_Sync_Firmware_Cashflow_Security_and_Strategy.md` ("Impromptu Google Meet Meeting")

## Summary
End-of-day founders sync covering new scale firmware and an upcoming iOS app release (after fixing a 45-second startup/recipe-link freeze bug), [[people/kostas-koukoravas]]'s newly built financial model showing significantly healthier cash flow than expected, a critical backend security audit by [[people/michael-michelis]] revealing 10+ vulnerabilities (including admin privilege escalation), Intelistyle staffing plans for [[people/john-karunungan]] following Guess's cancellation, customer reviews and affiliate seeding, and 2027 expansion strategy (Amazon US first, then UK; avoiding equity dilution).

## Key Discussion Points

### 1. Firmware & App Release
- [[people/kostas-koukoravas]] received/implemented new scale firmware with optimized exposure/register calculations for faster frame capture; works reliably indoors. Checked with [[people/michael-michelis]] about the camera buzzing noise on activation (Michael noted it appears resolved).
- Kostas moved to a multi-repo workspace in Cursor and automated simulator testing for the app.
- Fixed a 45-second freeze / race condition triggered on startup/onboarding when opening a recipe link. Updated backend beta (`2.024` in ASR). Kostas plans to manually test onboarding and submit the new app build for release.

### 2. Financial Model, P&L & Cash Flow
- [[people/kostas-koukoravas]] built a detailed financial plan and P&L model over the weekend and verified consistency between both.
- **P&L:** Projects ~7k net profit in December (in line with November's ~7k, with ~7k–9k steady-state).
- **Cash Flow:** Significantly healthier than previously feared, with lowest projected cash around 128k–158k (closing cash ~187k at end of December and ~200k in January even after paying for the inventory batch and accessories, with additional cash accumulating through March).
- **Key Reconciliation:** Net profit deducts the COGS of sold inventory, whereas cash flow does not because that stock was already paid for earlier.
- **US Fulfillment Margin Impact:** Modeled transitioning to US fulfillment from April onward, lifting margin by ~6–7% (net margin reaching ~11%) after factoring in domestic fulfillment and storage fees.
- Kostas plans to prepare KPIs tomorrow (Dec 22) and hold a pre-board sync with Michael ahead of the upcoming board meeting.

### 3. AI Tooling & Critical Backend Security Audit
- [[people/michael-michelis]] noted Google doubled subscriptions following the Gemini 4 Neon and Carbon launch; Michael stopped using Claude/Opus after it struggled with video edits and is consolidating workflows into Hermes (evaluating Hermes Desktop vs Slack; noted $1,000 in Claude credits remain available via API keys if needed).
- **Backend Security Vulnerabilities (URGENT):** Prompted by receiving 5 breach notifications from external services over the past week, Michael ran a basic security scan on Qalzy's backend and uncovered **at least 10 vulnerabilities**, including a critical privilege escalation flaw where a standard user can update their own user record to become an admin and delete all data. Both founders agreed to prioritize fixing these obvious security holes immediately.
- **MCP Server Idea:** Michael proposed building an MCP server for Qalzy as a marketing differentiator ("one of the first calorie tracking apps with MCP"). Kostas agreed it could appeal to a passionate niche, though BD, CES, and Amazon remain higher priority.

### 4. Customer Support (Athena), Reviews & Inbound Seeding
- [[people/kostas-koukoravas]] praised **Athena** (the EC2 AI support agent) for smart, employee-grade replies, noting it mainly just needs Redo returns connected to be even more autonomous.
- Both expressed concern about negative reviews ahead of Amazon launch (e.g., a complaint claiming Qalzy does not work with Indian food, despite Kostas testing it successfully in India). Agreed to configure Hermes/Athena to be much more proactive in soliciting reviews after positive customer support interactions.
- Discussed inbound requests from practitioners/partners asking for free scales (e.g., someone with 8 patients/week). Both noted at least ~3 people have ghosted after receiving free scales without contracts; agreed to steer such inbound requests toward Shopify Collabs / affiliate onboarding rather than sending unconditional free units.

### 5. Intelistyle Staffing: [[people/john-karunungan]]
- Following Guess's cancellation, Intelistyle only has the Australian clients left (~800 products, including Decuba / Threebyone).
- Reviewed John's contract: titled "Employment Agreement" with a 60-day notice / PILON clause, though the body explicitly defines him as a contractor ("styling services agreement", "entitled to offer your services as a contractor").
- Founders agreed to end John's engagement due to lack of client work and revenue (citing Guess's cancellation), offering to pay him through the end of the year.
- **Prerequisite:** Before notifying John, Kostas will message him to collect any remaining Decuba / outerwear merchandising rules.

### 6. App Feature Visibility, CRO & 2027 Growth Strategy
- **Website & App Store Updates:** Kostas flagged that Qalzy's new app features (Adaptive TDEE, Recipes, Recipe Sharing, Voice Log) are not showcased on the website or App Store listing. Debated making Adaptive TDEE a free scale feature vs keeping it premium; Michael argued app features exist to raise premium attach rate rather than scale conversion. Agreed to update the website/App Store to showcase new features, test a "free app features" section as a future CRO experiment, and explore in-app/email upsell triggers when users tap locked premium features.
- **Expansion & Funding:** Agreed to prioritize **Amazon US** first (targeting US scale before international expansion), followed by **UK** (large English-speaking market, SPG's home base, no new hardware plug required), and to revisit patent strategy soon. Discussed Dragon's Den and external funding; Michael strongly favored staying non-dilutive (using debt if needed rather than equity) and avoiding premature hiring, scaling through Meta ads and Amazon instead.

## Commitments & Action Items
- [[people/kostas-koukoravas]]:
  - Manually test app onboarding and submit the updated iOS build for release.
  - Prepare KPIs tomorrow (Dec 22) and schedule a pre-board sync with [[people/michael-michelis]].
  - Message [[people/john-karunungan]] to obtain the Decuba / outerwear merchandising rules before ending his engagement.
  - Add website/App Store feature visibility updates to the business backlog.
- [[people/michael-michelis]]:
  - Begin patching the **10+ backend security vulnerabilities** (starting with the user-to-admin privilege escalation flaw).
  - Connect Redo returns to Athena and make Athena/Hermes more proactive about requesting reviews from positive customer interactions.
  - Add firmware fairing/startup check-up item.

## Key Decisions
- **Backend Security Priority:** Immediately remediate the 10+ discovered backend vulnerabilities, starting with the user-to-admin privilege escalation flaw.
- **Intelistyle / [[people/john-karunungan]]:** Terminate engagement effective end of year due to Guess cancellation and lack of workload, after first retrieving Decuba/outerwear merchandising rules.
- **Affiliate vs Free Scale Policy:** Direct smaller inbound practitioner/partner requests to Shopify Collabs / affiliate setup instead of shipping unconditional free scales.
- **2027 Market Sequence:** Focus on scaling Meta Ads + **Amazon US** first, followed by **UK**; avoid dilutive fundraising and premature headcount.
