---
type: note
title: 'Qalzy Ops, Returns & Finance: Redo 16-Return Escalation, Portless Invoice Paid & Orders (#3143, #4263, #4196, #3993), Triple Whale API Cutoff, Meta Ads, Trybe & GMC'
date: '2026-12-30'
---

# Qalzy Ops, Returns & Finance: Redo 16-Return Escalation, Portless Invoice Paid & Orders (#3143, #4263, #4196, #3993), Triple Whale API Cutoff, Meta Ads, Trybe & GMC

**Date:** 2026-12-30  
**Related:** [[companies/qalzy]], [[companies/redo]], [[companies/portless]], [[companies/shopify]], [[companies/social-paradigm-group]], [[companies/google]], [[people/michael-michelis]], [[people/kostas-koukoravas]], [[people/cade-redo]], [[people/tine-portless]], [[people/maika-portless]]

## 1. [[companies/redo]] Salt Lake City Warehouse Escalation (16 Overdue Returns & Missing Inspection Photos)
- **20:40 EET (`18:40 UTC`) [SENT]:** [[people/michael-michelis]] emailed `support@redo.com` (CC [[people/kostas-koukoravas]]) escalating **16 delivered returns** at the Salt Lake City warehouse (Store ID: `6a1d3b376451dfa83b826e45`) sitting without inspection or grading since Dec 17 to 24 (all 16 have open "Escalate Processing" dashboard requests), plus missing inspection photos across the board including Order `#2868` (Tom Griffiths, `rtrn_4TCH8WWKTBSHM`, delivered Dec 16):
  - **Delivered Dec 17 to 18 (dock checked in Dec 21 to 22):**
    - `#3042` (Debra Schwiesow) | `rtrn_4PGT7RRB163X3` | Delivered Dec 17 | FedEx `61290375003858928739`
    - `#3254` (LaTisha T Taylor) | `rtrn_61KFXN57NHNS1` | Delivered Dec 17 | FedEx `61290375003858931609`
    - `#3018` (Elaine Holbrook) | `rtrn_3AJ738PAJR7F3` | Delivered Dec 18 | FedEx `61290375003859323601`
    - `#3009` (Michael Compton) | `rtrn_15KSJXKAG89XX` | Delivered Dec 18 | FedEx `61290375003858934709`
  - **Delivered Dec 22 to 24:**
    - `#3524` (David Sellers) | `rtrn_B0HSAQ9FNTCV` | Delivered Dec 22 | FedEx `61290375003859520932`
    - `#3258` (Chad Matthews) | `rtrn_2BVT7P0GVGD7G` | Delivered Dec 22 | FedEx `61290375003859120606`
    - `#3174` (Vrandita Virk) | `rtrn_4XSV4DHSR72HC` | Delivered Dec 22 | FedEx `61290375003859316771`
    - `#3010` (Andrew Barnett) | `rtrn_7PDC0PZ7ZYME7` | Delivered Dec 22 | FedEx `61290375003858608594`
    - `#3463` (Amy Vleminckx) | `rtrn_519CPGE4ED519` | Delivered Dec 22 | FedEx `61290375003859108895` *(no dock check-in yet)*
    - `#3517` (Jennifer Green) | `rtrn_1NWAMRECV96BM` | Delivered Dec 22 | FedEx `61290375003859254264`
    - `#3476` (Sandra Schleher) | `rtrn_68MQ9V4A4820C` | Delivered Dec 23 | FedEx `61290375003859378083`
    - `#3217` (Alexander Danovich) | `rtrn_64ZBJJ3P5DZJE` | Delivered Dec 23 | USPS `9202290426649600255625`
    - `#3273` (Reza Panahi) | `rtrn_4K390SPGSXKEC` | Delivered Dec 24 | USPS `9202290426649600280924` *(no dock check-in yet)*
    - `#3424` (Stacy Byrd) | `rtrn_2YZ20TP83XH88` | Delivered Dec 24 | FedEx `61290375003859104750`
    - `#3295` (Barb Pshigoda) | `rtrn_56H927SRSE4Y6` | Delivered Dec 24 | FedEx `61290375003859266168`
    - `#3414` (Deb Johnson) | `rtrn_33C03FS7K3YVW` | Delivered Dec 24 | FedEx `61290375003859633229` *(stale "Label creation failed" tag despite delivery)*
- **20:41 EET (`18:41 UTC`):** RedoAI verified all 16 have open Escalate Processing requests with no recorded warehouse inspection or photos; confirmed `#3463` and `#3273` lack dock check-in and `#3414` shows "Label creation failed"; confirmed `#2868` has a $179.10 refund and Factory Sealed grade recorded but no completed warehouse inspection or photos. Escalated to a human agent.
- **20:44 EET (`18:44 UTC`):** [[people/cade-redo|Cade from Redo]] confirmed Michael does not need to submit further processing requests. Redo will work with the Salt Lake City warehouse to reconcile all 16 returns, trace the two missing dock check-ins, confirm inspection dates for outstanding items, check what happened to `#2868`'s photos, and confirm how SLC will capture photos for every returned Qalzy scale regardless of grade.

## 2. [[companies/portless]] Billing & Shipment Escalations
- **Invoice `1085261222` ($12,174.11) Officially Marked Paid:**
  - **09:33 EET (`07:33 UTC`):** Portless Portal updated Invoice `1085261222` (`https://portal.portless.com/invoices/u8QF118Wcz6d2RDyue4H/show`, due Dec 29, 2026) to **Paid** (`$12,174.11` paid, `$0.00` remaining).
- **Order `#3143` (Cathleen Quinn, `cathleenquinn@optonline.net`, Glen Head NY, `QZ-01-WHT` x1, Shipped Nov 27) [LOST IN CUSTOMS]:**
  - **Dec 29 21:44 EET:** Michael escalated stalled tracking (`FLY1640318487` / USPS `9235990411394300749275`, stuck on Label Created since Nov 27 while 12 sibling orders delivered Dec 7 to 15).
  - **Dec 29 23:24 EET:** [[people/tine-portless|Tine from Portless Support]] confirmed the parcel has been held in US customs inspection since December 1 and classified it as **lost / unrecoverable**. Advised: for reshipment, create a new Shopify order + submit Shipment Issues Form for credit; for refund, submit Shipment Issues Form only.
  - **Dec 30 08:52 EET [SENT]:** Michael emailed Cathleen offering either a free replacement or a full refund. **Pending:** Customer preference + Portless Shipment Issues Form submission.
- **Order `#4263` (Calvin Kamalu, Orem UT, `QZ-01-BLK` x1, Shipped Dec 19, Chargeback Threat) [TRACING]:**
  - **07:43 EET [SENT]:** Michael escalated stalled tracking (`FLY1671775436` / USPS `9235990427704201353326`, stuck on Label Created after 11 days while 11 of 12 sibling orders are in transit/delivered; customer threatening chargeback).
  - **08:41 EET:** [[people/maika-portless|Maika from Portless Support]] reported parcel arrived LAX Dec 23 (01:05), cleared customs (12:40), picked up by broker (13:15), and handed to US service provider (14:00, all UTC+08:00), but USPS has not recorded an acceptance scan yet. Raised with Portless fulfillment team to trace urgently.
- **Order `#4196` (Derek Jordan, Florence MS, `QZ-01-WHT` x1, Shipped Dec 17, Cancellation Request) [IN TRANSIT]:**
  - **16:09 EET [SENT]:** Michael escalated stalled tracking (`FLY1667882693` / USPS `9235990427704201174679`) after customer asked to cancel and mentioned contacting his bank.
  - **17:39 EET:** [[people/tine-portless|Tine from Portless Support]] confirmed the parcel is **in transit and moving**: handed to carrier in Chicago Dec 27 (`FLY1667882693`, internal only) with a **USPS routing scan on Dec 29**. Delayed by peak holiday volumes; cannot be cancelled. **Action:** Update Derek Jordan.
- **Order `#3993` (Star Gray, Lucky star kennels, Calera AL 35040, `QZ-01-BLK` x1 + `QZ-PL-01` x1, Fulfillment `91371257`, Shipped Dec 12) [INVESTIGATION OPEN]:**
  - **20:17 EET [SENT]:** Michael requested carrier investigation (`FLY1654224831` / USPS `9235990427704200513561`) after USPS marked it "Out for Delivery" (12:10 UTC), "Rescheduled to Next Delivery Day" (15:30 UTC), and "Return to Sender Processed" (18:12 UTC) on Dec 22, last scanned Jamaica NY `11434` on Dec 26. Ticket created at 20:18 EET.
- **Returned to Sender Reshipment Tracking Updates (Dec 29 23:54 EET, to Kostas CC Michael):**
  - `PBID007752845` -> New Tracking Number: `420813423`
  - `PBID007833618` -> New Tracking Number: `420813422`

## 3. Platform Deadlines, Compliance & Merchant Center
- **Triple Whale Free-Plan API Access Cutoff (00:36 EET) [ACTION REQUIRED]:**
  - Reminder from `noreply@triplewhale.com` that API access ends on Triple Whale free plans on **Monday, January 11, 2027**; all API keys connected to Qalzy's shop will be revoked and requests will stop working unless on a paid plan.
- **[[companies/google|Google Payments]] Tax Residency Validated (12:18 EET):**
  - Tax residency information accepted, validated, and active for Payments Profile ID `6231-8798-7852` (emailed to `michael@qalzy.com` and `michael@nutrioscale.com`).
- **[[companies/google|Google Merchant Center]] December Store Quality Scorecards (Merchant Center ID `5790342972`):**
  - **United States (01:34 EET):** **Exceptional** (**Top Quality Store** badge earned) | Delivery time: `Fair`, Shipping cost: `Good`, Return window: `Exceptional`, Return cost: `Exceptional`, eWallet: `Great`, High resolution images: `Good`, Images per offer: `Incomplete`.
  - **United Kingdom (02:03 EET):** **Great** | Delivery time: `Good`, Shipping cost: `Fair`, Return window: `Exceptional`, Return cost: `Exceptional`, High resolution images: `Good`, Images per offer: `Incomplete`.
  - **New Zealand (08:24 EET):** **Exceptional** (**Top Quality Store** badge earned) | Delivery time: `Good`, Shipping cost: `Great`, Return window: `Exceptional`, Return cost: `Exceptional`, eWallet: `Great`, High resolution images: `Good`, Images per offer: `Incomplete`.
  - **Canada (11:17 EET):** **Great** | Delivery time: `Good`, Shipping cost: `Good`, Return window: `Exceptional`, Return cost: `Exceptional`, eWallet: `Great`, High resolution images: `Good`, Images per offer: `Incomplete`.
  - **Australia (20:45 EET):** **Great** | Delivery time: `Good`, Shipping cost: `Good`, Return window: `Exceptional`, Return cost: `Exceptional`, eWallet: `Great`, High resolution images: `Good`, Images per offer: `Incomplete`.

## 4. Meta Ads Billing (`1351291616909846`, Qalzy - Latest) & Trybe Digest
Nine Meta receipts in the 24-hour window totaling **$4,529.32 USD** (**$4,522.24** Advertising credit + **$7.08** Mastercard `6731`):
- **2026-12-29 22:37 EET (`20:37 UTC`):** `$897.80` (Advertising credit, TX `30098538406498565-30012688168416916`, range Dec 29 00:00 to 12:37) | CBO: `$856.11` (14,462 impr) | Q5: `$41.69` (397 impr)
- **2026-12-29 22:37 EET (`20:37 UTC`):** `$2.20` (Mastercard `6731`, ref `ZHS93N2UB4`, TX `30077034688648939-30106482532370815`, range Dec 28 00:00 to 23:59) | CBO: `$0.80` (18 impr) | Q5: `$1.40` (18 impr)
- **2026-12-30 03:19 EET (`01:19 UTC`):** `$3.32` (Mastercard `6731`, ref `KK9ZVL6UB4`, TX `30150560694629664-30015835848102148`, range Dec 28 00:00 to 23:59) | CBO: `$1.20` (26 impr) | Q5: `$2.12` (23 impr)
- **2026-12-30 03:19 EET (`01:19 UTC`):** `$896.68` (Advertising credit, TX `30098558459829892-30098558523163219`, range Dec 29 00:00 to 17:19) | CBO: `$853.63` (14,806 impr) | Q5: `$43.05` (419 impr)
- **2026-12-30 13:46 EET (`11:46 UTC`):** `$898.44` (Advertising credit, TX `30042809105404827-30087237697628638`, range Dec 29 00:00 to Dec 30 03:46) | CBO: `$822.01` (13,904 impr) | Q5: `$76.43` (847 impr)
- **2026-12-30 13:46 EET (`11:46 UTC`):** `$1.56` (Mastercard `6731`, ref `WTN78PWUB4`, TX `30108540832164989-30157691167249950`, range Dec 28 00:00 to 23:59) | CBO: `$0.32` (14 impr) | Q5: `$1.24` (26 impr)
- **2026-12-30 16:12 EET (`14:12 UTC`):** `$5.30` (Advertising credit, TX `30159766393709094-30400404756311928`, range Dec 29 00:00 to 23:59) | CBO: `$5.22` (55 impr) | Q5: `$0.08` (2 impr)
- **2026-12-30 17:48 EET (`15:48 UTC`):** `$909.56` (Advertising credit, TX `30120083081010760-30046223258396745`, range Dec 29 00:00 to Dec 30 07:48) | CBO: `$830.42` (11,463 impr) | Q5: `$79.14` (718 impr)
- **2026-12-30 20:35 EET (`18:35 UTC`):** `$914.46` (Advertising credit, TX `30111938221825247-30114227051596367`, range Dec 29 00:00 to Dec 30 10:35) | CBO: `$839.44` (12,411 impr) | Q5: `$75.02` (569 impr)
- **Combined Campaign Split:**
  - `SPG | Highest Vol | Sales | CBO`: **$4,209.15** (92.9%)
  - `SPG | Highest Vol | Sales | Q5 Seasonal Activation`: **$320.17** (7.1%)
- **Trybe Daily Digest (Dec 29 23:02 EET, `team@notifications.jointrybe.com`):**
  - **43 items to review:** 17 submissions awaiting review, 24 unread pre-enrollment creator outreach chats, 1 pending sample request.
  - **Ads yesterday:** 2 active ads, **$347.81 USD** spend.
