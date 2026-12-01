---
type: meeting
title: >-
  Qalzy Founders Morning Sync: Intelistyle Standup, Portless Escalations, Food
  DB & OpenSearch, Meta Ads & App Roadmap
date: '2026-11-30'
---

# Qalzy Founders Morning Sync: Intelistyle Standup, Portless Escalations, Food DB & OpenSearch, Meta Ads & App Roadmap

**Date:** 2026-11-30  
**Attendees:** [[people/michael-michelis]], [[people/kostas-koukoravas]], [[people/john-karunungan]]  

---

## Summary
Extended morning founders sync opening with a brief Intelistyle standup with [[people/john-karunungan]], followed by a deep operational and product review between [[people/michael-michelis]] and [[people/kostas-koukoravas]]. The founders addressed Portless shipping a high-risk fraud order despite a prompt hold request, US entity intercompany agreement progress with a new fixed-price accountant, OpenSearch and US food database accuracy gaps, Black Friday/Cyber Monday performance (~$160K monthly revenue trajectory, ~2x Triple Whale ROAS), inbound wholesale Amazon interest, winning Meta ad creatives and influencer guidelines, inventory depletion (~3,200 units left), and mobile app feature prioritization.

---

## Key Discussion Points

### 1. Intelistyle Standup
- [[people/john-karunungan]] (who lost his voice over the weekend) reported completing Guess and Cuba Shop the Loop on Friday.
- Today's priorities: continue Cuba, then Guess if time permits.

### 2. Portless Fulfillment Failures & US Entity Intercompany Agreement
- [[people/kostas-koukoravas]] expressed frustration that Portless shipped a Shopify high-risk fraud order (where the buyer changed the shipping address immediately after ordering) despite an email hold request sent ~30 minutes after purchase.
- Kostas engaged a more affordable, highly rated accountant (passing on a previous $400 quote he felt was deceptive) who confirmed an Intercompany Agreement for the US entity is standard and simple and will provide a fixed price.
- Moving inventory to the US remains #1 priority; Kostas planned to follow up with Flexport today.

### 3. Food Database, OpenSearch Query Quality & Barcode/Label Scanning
- Diagnosed US customer accuracy complaints: Open Food Facts (a French project) may be thin for US products. Evaluated Nutritionix (potential fallback if FatSecret introduces commercial fees) and rejected scraping Kroger as unreliable. Agreed Qalzy should build its own proprietary database from user-submitted foods rather than letting submissions disappear.
- Identified **OpenSearch query logic** as the primary root cause of accuracy misses (AI often recognizes the food correctly, e.g., marinara or branded granola, but basic OpenSearch queries return poor matches like asparagus or generic granola).
- Noted barcode scan misses and nutrition label scanning sometimes selecting other text on packaging; agreed flash can degrade recognition (default remains off).

### 4. BFCM Revenue, Amazon Wholesale Inquiry & Meta Ads Performance
- BFCM running at ~2x ROAS overall on Triple Whale; November revenue approaching **$160,000** (>3x up). Both felt the Lifetime Premium offer is overly generous given ongoing AI costs and lost subscription revenue.
- Reviewed an inbound Amazon agency inquiry ("Gorilla", managing Hume Health at thousands of units/month, $239 MSRP, ~5,000-unit wholesale buys + Amazon PPC). Kostas voiced concerns over Amazon review/Vine risk and DTC channel cannibalization (30% Amazon cut + next-day delivery pulling Facebook traffic). Agreed to potentially talk to learn how they operate, but not ready to launch on Amazon yet.
- Reviewed Meta ad winners: Moussaka (*"Calorie counting is hard"*), original Pixar musical video (357 reach, 3 sales, ~7.6 ROAS), ingredient-by-ingredient edit, Ronaldas's old *"One Gift, Better Health"* ad gaining traction, and real-human influencer creatives.
- Discussed AI drama ads via Seedance 2.5 Pro (~1,500 credits / ~$75 Higgsfield monthly sub; Mini/Flash quality too low, Higgsfield has content restrictions).
- Influencer brief rule: instruct creators to show the Qalzy scale in the **first frame** to trigger curiosity and stop the scroll; also plan *"What I eat in a day"* ads.

### 5. Inventory Warning & App Roadmap Prioritization
- Noted inventory is down to ~3,200 scales (~half of the 6,000 batch sold); must place the next manufacturing order soon.
- **App Feature Priority:** Agreed to build **custom/variable daily calorie & macro targets** first (high user demand for MyFitnessPal parity) ahead of meal planning.
- **Recipes & Grocery Lists:** Agreed FatSecret recipes are poor; plan to replace them with a curated/scraped recipe dataset featuring calorie/protein filters (e.g., 300/600 kcal or slider + protein/diet tags), external attribution links, and shopping list integration.
- **Badges & UI:** Reviewed badges (AI scans, barcode scans, recipes, foods, kg lost); hide weight-loss badge for gain/maintenance goals. Michael noted canceling his $60/mo Cursor subscription to leverage free Gemini credits or Claude directly.
- **Support/Feature Triage:** Start date on weight chart (interesting), duplicate recipe (easy to implement), bulk delete recurring meals (verify), meal photo export (low priority).
- **Post-BFCM PDP A/B Test:** Keep control carousel images with text overlays and inject 1–2 clean new product visuals rather than plain uncurated images.

---

## Commitments & Action Items
- [[people/kostas-koukoravas]]: Follow up with Flexport regarding US inventory transition.
- [[people/kostas-koukoravas]]: Obtain fixed-price quote from the new accountant for the US entity Intercompany Agreement.
- [[people/michael-michelis]]: Follow up with influencers who have received scales and instruct them to feature the Qalzy scale in the first frame.
- [[people/michael-michelis]]: Prioritize implementing custom/variable daily calorie & macro targets in the app ahead of meal planning, plus minor UI bug fixes and badge adjustments.
- [[people/michael-michelis]] & [[people/kostas-koukoravas]]: Investigate OpenSearch query improvements and label/barcode prompt tuning as top product accuracy priorities.

---

## Key Decisions
- **App Roadmap Sequence:** Build custom daily calorie/macro targets before meal planning; treat OpenSearch query quality as the highest-impact accuracy fix.
- **Amazon Channel:** Hold off on launching Amazon wholesale/PPC for now while focusing on scaling DTC; optionally take a discovery call only.
- **Influencer Creative Standard:** Require creators to display the Qalzy scale in the opening frame.
