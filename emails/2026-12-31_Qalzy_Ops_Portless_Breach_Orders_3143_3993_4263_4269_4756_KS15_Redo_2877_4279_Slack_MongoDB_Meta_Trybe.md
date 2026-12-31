---
type: note
title: 'Qalzy Ops, Security & Fulfillment: Portless Intercom Breach & Orders (#3143, #3993, #4263, #4269, #4756, KS15), Redo (#2877, #4279), Slack Pro, MongoDB Atlas, Meta Ads & Trybe'
date: '2026-12-31'
---

# Qalzy Ops, Security & Fulfillment: Portless Intercom Breach & Orders (#3143, #3993, #4263, #4269, #4756, KS15), Redo (#2877, #4279), Slack Pro, MongoDB Atlas, Meta Ads & Trybe

**Date:** 2026-12-31  
**Related:** [[companies/qalzy]], [[companies/portless]], [[companies/redo]], [[companies/shopify]], [[companies/slack]], [[companies/mongodb]], [[companies/semrush]], [[companies/social-paradigm-group]], [[people/michael-michelis]], [[people/kostas-koukoravas]], [[people/aires-portless]], [[people/jay-portless]], [[people/maika-portless]], [[people/maria-portless]], [[people/nela-portless]], [[people/krista-redo]]

## 1. [[companies/portless]] Security Notice (Intercom Data Breach)
- **2026-12-31 02:03 EET (`00:03 UTC`, from `trust@portless.com`):**
  - Portless disclosed receiving notice from Intercom on **December 28, 2026** of unauthorized access to contact records inside Portless's Intercom account between **July 15 and July 22, 2026**, using access tokens belonging to integrations connected to Portless's account.
  - **Potentially Exposed:** Name, email address, phone number, location, browser and device details, and activity dates. (Intercom could not confirm which individual records were returned.)
  - **Not Affected:** Conversations, messages, and tickets were not accessed; nothing was changed or deleted.
  - **Mitigation & Guidance:** Portless rotated affected access tokens and is auditing connected integrations. Warned customers to beware phishing/impersonation claiming to be Portless and to verify any bank or payment change request via usual Portless contacts.

## 2. [[companies/portless]] Active Orders, Disputes & Kickstarter Fulfillment
- **Order `#3143` (Cathleen Quinn, `cathleenquinn@optonline.net`, `QZ-01-WHT` x1, Lost in US Customs) [URGENT REFUND REQUEST IN SPAM]:**
  - **Dec 30 21:13 EET (`19:13 UTC`) [UNREAD, SPAM]:** Customer replied to Michael's Dec 30 replacement-or-refund offer: *"Please refund my money to my method of payment ASAP"*.
  - **Next Steps:** Issue full Shopify refund immediately, email confirmation to Cathleen, and submit Portless Shipment Issues Form for credit on lost shipment `FLY1640318487` / USPS `9235990411394300749275`.
- **Order `#4756` (Deborah Stevens, Methuen MA, Pipe17 `1b605ff8777a9256`, Portless `_4756`) [SKU SWAPPED, MIRROR IN SHOPIFY]:**
  - **12:34 EET [SENT]:** [[people/michael-michelis]] requested urgent color swap from `QZ-01-WHT` to `QZ-01-BLK` while retaining `QZ-CC-01` (Carrying Case).
  - **20:29 EET [UNREAD]:** [[people/aires-portless|Aires from Portless Support]] confirmed the change is complete (`Removed: QZ-01-WHT`; `Updated Items: QZ-CC-01, QZ-01-BLK`), moving to preparation and shipping within 24 to 48 hours. Requested Qalzy mirror the same update in Shopify to stay aligned across platforms.
- **Order `#3993` (Star Gray, Lucky Star Kennels, 631 County Road 800, Calera AL 35040, USPS `9235990427704200513561`) [PORTLESS LABELING DEFECT DISPUTE]:**
  - **Dec 30 21:06 EET [UNREAD]:** [[people/jay-portless|Jay from Portless Support]] reported no definitive carrier reason for the Dec 22 same-day RTS, but found that the company name (`Lucky Star Kennels`) was missing from the shipping label. Noted parcel has not yet reached Portless's overseas warehouse (returns take 7 to 60 days) and stated Portless does not cover reshipment for "invalid or incomplete address."
  - **Dec 30 23:11 EET [SENT]:** [[people/michael-michelis]] pushed back with proof from both Shopify and Pipe17 showing `"Lucky star kennels"` was included in the shipping address passed to Portless, establishing a Portless label-generation defect rather than an incomplete customer address. Requested Portless confirm coverage of reshipment/shipping costs and investigate why Pipe17's company field was dropped on the USPS label; awaiting customer address confirmation and Portless response.
- **Order `#4263` (Calvin Kamalu, Orem UT, `FLY1671775436` / USPS `9235990427704201353326`, Chargeback Threat) [IN USPS NETWORK / BACKLOG]:**
  - **Dec 31 00:29 EET [UNREAD]:** [[people/maika-portless|Maika from Portless Support]] followed up confirming the parcel is already inside the USPS network and delayed by peak-season USPS facility queues (not classified as lost). Team expects a USPS scan soon.
- **Order `#4269` (Marie Dionne, Casper WY, `QZ-01-BLK` x1, `FLY1695958065` / USPS `9235990427704201386157`) [USPS TRACE OPEN]:**
  - **Dec 30 21:34 EET [SENT]:** Michael escalated stalled shipment (shipped Dec 19, still stuck on Label Created Dec 18 while 11 of 12 sibling orders moved/delivered).
  - **Dec 30 21:53 EET:** [[people/maria-portless|Maria from Portless Support]] confirmed the parcel left the warehouse Dec 19 and Portless asked the shipping partner to trace `#4269` with USPS (`https://ordertrackingupdate.aftership.com/9235990427704201386157`).
- **Kickstarter Import Batch `#15` (to [[people/kostas-koukoravas]]):**
  - **10:36 EET [UNREAD]:** [[people/nela-portless|Nela from Portless Support]] confirmed all **5 orders** from Kickstarter import batch `#15` have been successfully imported into Portless and are moving to fulfillment (ticket resolved).

## 3. [[companies/redo]] CES Shipment & Salt Lake City Return Escalation
- **Order `#4279` (12 CES 2027 Demo Scales Shipped via UPS):**
  - **16:27 EET [UNREAD, from `info@qalzy.com`]:** Automated Shopify shipping confirmation that Order `#4279` (`[Redo] The World's First AI Scale That Automatically Counts Calories x 12`, White) shipped on schedule on Dec 31 via **UPS tracking `1Z2K45980320197823`** (bound for Excalibur Hotel, Las Vegas for CES 2027).
- **Return `#2877` (Tammy LaValley, `lavalleyfamily@gmail.com`, `rtrn_66RC3FB3VREFH`, `QZ-01-WHT`, Refund `$179.10`, USPS `9202290426649600221330`):**
  - **12:44 EET [SENT]:** [[people/michael-michelis]] escalated stuck-in-transit Return `#2877` (Store ID `6a1d3b376451dfa83b826e45`, Shipment `rsh_4KX2VYSN6GZ2C`), noting SLC logged dock check-in on Dec 21 at 17:34 UTC (`ii_33M93GVF5EJT8`, tote `Tech Sta.-ST-001` / `sl_5WBR3B51SAJJG`) without a final USPS delivery scan, blocking the Escalate Processing button.
  - **12:46 EET:** RedoAI verified the Dec 21 check-in record with zero inspection, grade, or photos and routed to human support.
  - **13:09 & 13:40 EET [UNREAD]:** [[people/krista-redo|Krista from Redo]] confirmed SLC logged Return `#2877` on Dec 21 without a USPS delivery scan and instructed the Salt Lake City team to confirm the unit, mark it received, and complete inspection, grading, and photos so Qalzy can process the `$179.10` refund.

## 4. Infrastructure & Platform Updates ([[companies/slack]], [[companies/mongodb]], [[companies/semrush]])
- **[[companies/slack]] Pro Plan Upgraded (Dec 30 21:43 EET, to `michael@nutrioscale.com`):** Confirmation that `qalzy.slack.com` upgraded to Slack Pro, unlocking >90-day search history, Slack Connect channels, channel summaries, and unlimited app integrations.
- **[[companies/mongodb|MongoDB Atlas]] Weekly Query Performance Report (`QalzyDB`, Project 0, UNREAD, 19:23 EET):**
  - Top 5 query shapes over past 3 days (as of Dec 31, 2026 17:22 UTC):
    - `22987F6A...` | `nutrioscale_db.foods` | **2,464 ms avg** | 406 runs | **13,657:1** Docs Examined:Returned ratio *(high priority indexing review)*
    - `8C3290B1...` | `nutrioscale_db.diary_entries` | **109 ms avg** | 19,993 runs | **64:1** ratio
    - `1E419923...` | `nutrioscale_db.diary_entries` | 20 ms avg | 18,076 runs | 1:1 ratio
    - `9C04A3D8...` | `nutrioscale_db.capture_events` | 4 ms avg | 111,873 runs | 1:1 ratio
    - `231A9882...` | `nutrioscale_db.diary_entries` | 3 ms avg | 185,788 runs | 1:1 ratio
- **[[companies/semrush]] Position Tracking Update (`qalzy.com`, 01:14 EET):** Weekly tracking email failed to render (`This email cannot be displayed due to an unexpected error`).

## 5. Meta Ads (`1351291616909846`, Qalzy - Latest) & Trybe Digest
- **20 New Year Sale Image Ads Approved (15:44 EET):** Batch `31-12-2026_asset 2/3` (`a1` to `a4`, e.g., `Image_11`, `Image_14`, `Image_16`, `Image_19`) featuring Greek yogurt high-protein copy and 43% OFF New Year Sale offer approved and scheduled/running.
- **4 Meta Ads Billing Receipts Totaling $3,108.62 USD** (100% funded by **Advertising credit**):
  - **2026-12-30 23:56 EET (`21:56 UTC`):** `$901.90` (TX `30165736823112051-30050681604617577`, range Dec 29 00:00 to Dec 30 13:56) | CBO: `$820.79` (13,077 impr) | Q5: `$81.11` (764 impr)
  - **2026-12-31 05:13 EET (`03:13 UTC`):** `$907.50` (TX `30098753899810351-30035046492847750`, range Dec 29 00:00 to Dec 30 19:13) | CBO: `$842.99` (16,295 impr) | Q5: `$64.51` (639 impr)
  - **2026-12-31 16:12 EET (`14:12 UTC`):** `$395.10` (TX `30126216663730738-30062175390134865`, range Dec 29 00:00 to Dec 30 23:59) | CBO: `$368.74` (7,207 impr) | Q5: `$26.36` (290 impr)
  - **2026-12-31 18:55 EET (`16:55 UTC`):** `$904.12` (TX `30420447774307626-30110443981974668`, range Dec 30 00:00 to Dec 31 08:55) | CBO: `$821.09` (13,090 impr) | Q5: `$83.03` (692 impr)
  - **Combined Campaign Split:**
    - `SPG | Highest Vol | Sales | CBO`: **$2,853.61** (91.8%)
    - `SPG | Highest Vol | Sales | Q5 Seasonal Activation`: **$255.01** (8.2%)
- **Trybe Daily Digest (Dec 30 22:32 EET):**
  - **48 items to review:** 19 submissions awaiting review, 1 unread chat conversation, 26 unread pre-enrollment creator chats, 1 pending sample request.
  - **Ads yesterday:** 2 active ads, **$221.16 USD** spend.
- **Trybe Creator Departure (Dec 31 20:52 EET, UNREAD):** Elizabeth Pugh chose to leave Qalzy; enrollments deactivated and pending sample requests cancelled (approved submissions and earnings remain intact).
