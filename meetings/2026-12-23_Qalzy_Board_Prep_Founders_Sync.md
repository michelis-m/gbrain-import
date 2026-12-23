---
type: meeting
title: 'Qalzy Board Prep & Strategy Sync: Reviews, KPIs, Inventory, Patent & Distribution'
date: '2026-12-23'
---

# Qalzy Board Prep & Strategy Sync: Reviews, KPIs, Inventory, Patent & Distribution

**Date:** 2026-12-23 (completed ~13:30 EET / 11:30 UTC; ~93 minutes)  
**Attendees:** [[people/michael-michelis]], [[people/kostas-koukoravas]]  
**Company:** [[companies/qalzy]]  
**Related:** [[people/jeffrey-faustin]], [[people/myca-k]], [[companies/jenson-ventures]], [[companies/portless]], [[companies/optimonk]], [[companies/amazon]]  
**Raw Transcript:** `transcripts/raw_2026-12-23_Qalzy_Board_Prep_Founders_Sync.md` ("Board prep")

## Summary
Founders sync held immediately before the December 23 [[companies/qalzy]] Board meeting with [[people/jeffrey-faustin]] ([[companies/jenson-ventures]]). [[people/michael-michelis]] and [[people/kostas-koukoravas]] aligned on review-generation strategy after a lengthy negative review, reviewed November KPIs and Xero financials, assessed inventory constraints and [[companies/portless]] fulfillment frustrations, reviewed US/international patent status, and debated competitive moat strategy (Amazon US first vs. international expansion, rejecting OEM deals in favor of patent licensing, and testing TikTok influencers).

## Key Discussion Points

### 1. Customer Review Generation Strategy (Urgent Priority)
- **Trigger:** Discussed an unusually long, obsessive negative review (plus a YouTube review whose comment section was harsh), agreeing the only durable fix is generating high volumes of genuine positive reviews to outweigh outliers.
- **Athena Playbook:** Reviewed recommendations from Athena (Qalzy's AI assistant): target top user cohorts, send a CSAT survey first ("How satisfied are you?"), and route 9/10 promoters to a follow-up review request; also trigger existing in-app review prompts on 7-day streaks, badges, and weight-loss milestones (only 1 to 2 prompts needed to wire up).
- **Incentive Risks:** Brainstormed offering a free 30-day or 3-month subscription extension, extended warranty, or a free plate ($10 cost once US fulfillment is live). Noted Athena's warning that Trustpilot places public warning banners on accounts caught incentivizing/bribing reviews, and Apple can block gated review incentives.
- **Shopify / CES Review Sources:** Discussed automated Trustpilot invites ~20 days post-purchase via Shopify, and asking CES 2027 demo/review-unit recipients for honest reviews. Kostas emphasized review generation must start immediately.

### 2. App Build, Security & AI Recipe Recognition
- Briefly checked on app security fixes and next build scope.
- **Recipe Recognition Hallucinations:** Kostas tested oats/porridge recognition in the morning; it matched his usual recipe, but when tested on his daughter Selena's bowl of plain oats, it still misclassified it as the same recipe. Michael noted logging *melomakarono* daily with similar repetition concerns.
- Kostas worked with AI to implement an updated recognition flow (passing ingredient quantities along with ingredients, accounting for texture differences, and adding structured validation to prevent hallucinations), pending testing. Michael noted newer, smarter models often perform better with fewer overly rigid rules than older models required.

### 3. Board KPIs, ARR Discrepancy & Xero Financials
- **Top-Line & Efficiency:** Noted improved ROAS, lower churn, and a slight dip in activation vs. the strong prior month. Newsletter share of sales dipped because overall sales surged; newsletter opt-in rate was unavailable after Michael shut down [[companies/optimonk]] (was ~6% in Google Analytics prior to shutdown).
- **Subscription Attach Rate (9%):** Paid attach rate dropped to 9% because the Black Friday promotion included a free lifetime subscription (excluded from paid attach; tracked via Kostas's script in `nutrio-engine`).
- **App ARR Measurement Distortion:** App ARR appeared down because Apple reports App Store MRR directly, whereas Google Play only reports cash subscription revenue collected that month (mixing monthly and annual purchases). Michael's analytics script (monthly x 12 + yearly minus refunds/cancellations) showed ARR rising from ~34k last month to ~40k now. Agreed to reconcile the formula.
- **Xero Reconciliation:** Operating profit reconciled around ~£9k (earlier calculations varied between £7k and £9k depending on stock/COGS recognition timing); noted prior months in Xero had to be recalculated.

### 4. Influencer Program & [[people/myca-k]] (Fiverr) Request
- Influencer program is live and delivering ~1.97x ROAS.
- Michael flagged a Fiverr message from UGC creator [[people/myca-k]] (whose video Qalzy is still running after ~6 months despite originally buying ~2 months of usage rights) asking permission to list Qalzy as a featured client / case study on her Fiverr profile.
- **Risk Assessment:** Kostas expressed concern that listing Qalzy on Fiverr exposes the ad as paid UGC and would look bad if linked alongside a Trustpilot review. Suggested allowing her to showcase a clip from the video only if the brand name "Qalzy" is never mentioned in the video or description. Michael also considered asking her for an app store review.

### 5. Inventory Crunch, Ad Pacing & [[companies/portless]] Frustrations
- **Stock Shortage:** Running low on scales; targeting ~40 to 46 sales/day to stretch stock. Placed an urgent **10,000-unit** manufacturing order, targeting **2,000 units by end of January** and **8,000 units by mid-March 2027** (Kostas misspoke "2026" in audio; confirmed 2027 in Board Minutes). Next batch will ship directly to the US.
- **Ad Spend & ROAS Floor:** Michael proposed reducing ad budget over Christmas Eve and Christmas Day. Kostas noted Qalzy loses money at or below **1.8x ROAS** (e.g., 1.56x); Michael stressed needing **2.2x+ ROAS** to cover full costs.
- **Annualized Run Rate:** Michael highlighted Qalzy's last-30-day annualized run rate of ~$3.5M (~$1.8M annualized revenue per employee).
- **[[companies/portless]] Issues:** Both agreed fulfillment from China is the primary growth limiter and drives customer support load (orders stuck in "Label Created / USPS Awaiting Item" despite Portless claiming AfterShip shows movement). Michael described choosing Portless as their "biggest business mistake."
- Kostas also vented frustration about an external service provider (ASR unclear on exact name) repeatedly missing deadlines despite 4.8-star reviews.

### 6. Patent Strategy & Recent App Releases
- **US Patent Granted:** Confirmed US patent is granted. Regarding the 5-week gap where the Provisional and Utility filings were not linked, Michael confirmed they chose not to spend money trying to retroactively link it, transferred all filings to their new patent attorney, and set an AI reminder to check after February whether any conflicting filing appeared in that 5-week window.
- **International Filings:** Need to decide next jurisdictions. Kostas views **EU and UK** as strong bets; need to evaluate whether **Canada and Australia** justify the cost.
- **App Feature Highlights for Board:** Voice Log, Recipe Sharing, Gamification, and UI reskin (Liquid Dark and Liquid Light themes).

### 7. Strategic Debate: Moat, [[companies/amazon]], OEM, International & TikTok
- **Competitive Defense & [[companies/amazon]] First:** Kostas asked how Qalzy defends if a major incumbent like MyFitnessPal launches a camera scale. Michael advocated launching on **Amazon US first** with an aggressive review-seeding strategy (sending ~200 units to seed verified reviews, targeting ~60% review conversion) to build a first-mover review moat before seeking a strategic investor.
- **No OEM Deals at CES 2027:** Kostas expects ~50% of B2B booth visitors at CES to ask for OEM deals. Michael firmly rejected OEM partnerships, citing James Dyson's regret over early licensing/OEM quality loss and Steve Jobs building Apple Stores to control end-to-end customer experience. **Position:** No OEM; if big brands want the tech, license the patent (Oura model).
- **International Expansion vs. US Focus:** Kostas argued for raising capital to expand into UK, Canada, and Australia so ad budget can scale across geographies when US ROAS hits diminishing returns, noting both founders are maxed out working until 9 PM daily. Michael countered that the US alone can reach $100M, US creative demos (plus AI dubbing/accent adaptation) transfer across English-speaking markets, and becoming #1 in the US comes first (with Canada potentially an easier test).
- **AI Tooling Tangent:** Briefly discussed AI agent workflows (Kostas noted Claude's local Linux VM footprint grew to 13 to 14 GB; Michael praised Hermes's lightweight UI and multi-agent DB collaboration over isolated Cursor workflows) and shifting search/AI-answer economics.
- **TikTok Influencers & TikTok Shop:** Michael proposed testing TikTok influencers within the existing creator video pipeline to test paid ads and organic lift. Kostas noted he already reached out to TikTok Shop to meet at CES (no reply yet), but questioned prioritization vs. reviews and Amazon, noting Qalzy's buyers skew 35+ and stressing attention to detail on Meta creatives given tight 2.0x vs. 1.8x margins. Agreed TikTok can be tested after reviews and CES.
- **Healthcare Providers:** Kostas noted nothing has been executed yet on healthcare provider outreach before wrapping up for the Board meeting starting in two minutes.

## Commitments & Action Items
- [[people/kostas-koukoravas]] & [[people/michael-michelis]]:
  - Immediately prioritize and divide work on the **customer review generation system** (CSAT survey gating to 9/10 promoters + wiring in-app review prompts to 7-day streaks, badges, and weight-loss milestones, while staying compliant with Trustpilot and Apple policies).
  - Reconcile and fix the **App ARR formula** across Apple App Store MRR and Google Play monthly/annual subscriptions.
  - Lower Meta ad spend over Christmas Eve/Day and pace volume (~40 to 46 sales/day) to manage January stockout risk until the 2,000-unit expedited delivery arrives.
  - Decide on **international patent jurisdictions** (EU and UK likely; evaluate Canada and Australia).
  - Finalize **Amazon US launch & review-seeding plan** (~200 seeded units) and execute CES 2027 B2B stance (no OEM; patent licensing only).
- [[people/kostas-koukoravas]]:
  - Test the newly implemented AI recipe recognition update (ingredient quantities + structured validation) to resolve meal/oats misidentification.
  - Follow up on TikTok Shop meeting request for CES 2027.
- [[people/michael-michelis]]:
  - Decide how to respond to [[people/myca-k]]'s Fiverr request to feature Qalzy (if approved, restrict to a clip with no "Qalzy" brand mention in video or description).
  - Maintain the post-February AI reminder checking for any filings during the 5-week provisional-to-utility patent gap.

## Key Decisions
- **Review Generation is Immediate Top Priority:** Bury negative outlier reviews by scaling compliant, high-volume promoter review collection (CSAT gating + in-app milestone prompts).
- **No OEM Partnerships:** Maintain end-to-end control of hardware and customer experience; at CES 2027, reject OEM requests and only consider patent licensing.
- **US Patent Gap Closed Out:** Do not spend funds retroactively linking the 5-week provisional-to-utility gap; rely on the granted US patent under the new attorney and monitor post-February.
- **Prioritization Order:** Reviews, CES 2027, US fulfillment/inventory, and Amazon US launch take precedence before expanding into TikTok influencer tests or international markets.

## Verification Notes (ASR Audit)
- Transcript audio was mixed Greek/English with noisy auto-transcription. Key terms verified against same-day emails and Board Minutes: "Stopping Mark" = [[companies/optimonk]], "Η ΜΜΕΚΑ / μικές τάδειες" = [[people/myca-k]] requesting a Fiverr case study, "97 ΡΟΣ" = 1.97x influencer ROAS, "Transpilot" = Trustpilot, "Μαι φίλεσταλ" = MyFitnessPal, "χερμές" = Hermes.
- Kostas misspoke "mid-March 2026" at 00:52:17; confirmed as **mid-March 2027** in the Board Minutes emailed later the same day.
- Around 00:53:21, the vendor/accountant name referenced for missed deadlines was garbled in ASR ("στις άλλους ακάντων") and is intentionally left unnamed to avoid speculation.
