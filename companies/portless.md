---
type: company
title: Portless
aliases:
  - portless.com
  - Portless Portal
  - support@portless.com
  - implementations@portless.com
  - info@portless.com
  - inbounding@portless.com
subtype: company
source_kind: put_page
ingested_via: put_page
ingested_at: '2026-10-24T23:14:27.893Z'
trust_tier: agent_written
---

# Portless

Qalzy's cross-border fulfilment provider, shipping direct-to-consumer from warehouses in China. Qalzy's inventory is inbounded to a non-bonded warehouse in Shenzhen for inspection before moving to a bonded facility, and orders flow from Shopify into Portless' WMS through Pipe17 (`Portless & Qalzy Onboarding Recap and Next Steps`).

## Current state

- Onboarding kickoff call was 3 June 2026; go-live was gated on inventory arriving and being inbounded, and slipped repeatedly through July (`Portless & Qalzy Onboarding Recap and Next Steps`, `Expecting to send Qalzy White tomorrow`).
- Named contacts in the corpus: Shane Buckley (shane@, runs the relationship and escalates internally), Wesley (bonded inbounding and supplier coordination), Jake and Jeff (implementations@), Chloe (chloe@, ran the Greek delivery investigation), Craig (craig@), Aeri (bonded inbound registration), Pamela (implementation), and support agents Ryan, Jessa, Tina ("Portless Leadership"), Janeth, Kristine, Edlyn, Carlo and Tamz.
- Customer-facing systems: the Portless Portal at portal.portless.com (Kostas and Michael both have logins) and a support ticket queue. Pipe17 is managed entirely by Portless; Qalzy does not need access.
- Compliance surface Qalzy had to satisfy: Brand Authorization Form, Chinese Supplier Disclosure (one Airtable form per supplier, including accessory suppliers), Factory MID per manufacturer, transport safety certificates, and a packing and labelling SOP.
- Operational constraints stated by Portless: recipient names must not exceed 21 characters and cannot contain numbers; no shipping to APO/military addresses; some routes are DHL-only and require declared value of at least $175 / €105; inbound to bonded takes roughly 48 hours after receipt.
- A pattern of self-inflicted integration failures has run through the relationship: manually CSV-imported orders were silently auto-held by a new automation Portless' own team did not know about; the Pipe17 routing rule that sends orders to the WMS was never enabled; and on manual imports the recipient phone number was mis-mapped into the customer name field, stripping contact details from orders (`[URGENT] Qalzy orders on hold`, `Problems with multiple orders in Greece`).
- That missing-phone-number defect is the root cause of failed deliveries across Greece and Finland, and Chloe acknowledged it as "a miss on our side" on 12 August, committing to cross-check all manually created orders, ship and deliver promptly, and give regular updates on exceptions.
- Additional live defects Qalzy has reported: last-mile tracking showing "delivered" when first-mile shows otherwise and the customer has nothing (Greece and Hong Kong), a parcel delivered to the wrong recipient, missing items in an order, and last-mile tracking numbers that do not resolve on the carrier's own site.
- On 14 August, Tina from Portless leadership produced a shared "Qalzy - Order Issue Tracker" covering the 13 orders raised so far, with status, issue, actions taken and next steps, and invited Qalzy to add more.
- Carriers seen in the Qalzy flow: DPD and ACS in Greece, Matkahuolto in Finland, DHL for restricted routes.
- **Security & Operational Updates (2026-12-30 to 2026-12-31):**
  - On 2026-12-31 (`trust@portless.com`), Portless disclosed an Intercom data breach affecting contact records in Portless's Intercom account between July 15 and 22, 2026 via compromised integration tokens (potentially exposing name, email, phone, location, device details, and activity dates; no conversations/tickets accessed).
  - On 2026-12-30, [[people/jay-portless]] confirmed the company field (`"Lucky Star Kennels"`) was missing from Order `#3993`'s shipping label despite Shopify and Pipe17 passing it; [[people/michael-michelis]] demanded Portless cover reshipment and fix the Pipe17-to-USPS label field drop.
  - On 2026-12-31, [[people/nela-portless]] confirmed Kickstarter import batch `#15` (5 orders) processed, and [[people/aires-portless]] completed an urgent SKU swap (`QZ-01-WHT` to `QZ-01-BLK`) on Order `#4756`.
  - On 2027-01-01, [[people/maika-portless]] confirmed Order `#4263` (`9235990427704201353326`) scanned at USPS Salt Lake City UT Distribution Center on Dec 31 (5:26 PM). Separately, [[people/michael-michelis]] escalated stalled Order `#4257` (Zack Smith, Milwaukie OR, `FLY1662081086` / USPS `9235990427704201441047`, 14 days post-ship with no USPS handoff scan), and [[people/kostas-koukoravas]] asked Michael to send Kickstarter batch `#15` tracking numbers for a support request.

## Open threads

- `Problems with multiple orders in Greece` — PBID007766338 was logged as refused by the recipient, but Michael phoned him on 14 August and he denies refusing; Portless has been asked to update the phone number and redeliver. PBID007753148 is still pending self-pickup.
- `Order PBID007833592` — reported 13 August as showing delivered with the customer having received nothing. No reply in the thread.
- `URGENT: Return to sender - Multiple issues with orders without contact info` — PBID007759786 appears to have been delivered to the recipient of a different order; retrieval requested 13 August, unanswered.
- `Customs Issues | Qalzy` — PBID007753408 under routine customs inspection since 8 August with no release date.
- Kostas' 12 August request for working carrier tracking numbers and contact details for every carrier used, not just DPD, is not answered in the corpus.
- Michael's standing request that Portless proactively surface any other orders failing for missing phone numbers so Qalzy can warn those customers is acknowledged but not yet delivered.

## Pricing & Duties

- **US Duties & Tariffs:** Portless collects and bills US duties directly.
  - Scale standalone: $3.42 per Qalzy AI scale.
  - Blended: $6.16 per order ($3.42 × 1.8 units/order average attach rate).
  - Note: This supersedes earlier preliminary assumptions that US shipments were under de minimis threshold and tax/duty-free.

## Gaps

- Specific freight contract terms, SLA, or volume commitments beyond verified per-unit US duties ($3.42 scale, $6.16 blended).
- Daily shipping capacity. Kostas asked twice ("how many orders can you ship per day?") and was never given a number.
- Where Portless is headquartered and how its US, Chinese and support operations are organised.
- Whether a formal account manager is assigned. Shane behaves like the commercial owner but is never described as one.
- Whether the manual-import phone-mapping defect has actually been fixed, versus mitigated by manual cross-checking.
- Whether any credits, refunds or remediation were offered for the delivery failures.

## See also

- [[companies/qalzy]]
- [[people/kostas-koukoravas]]
- [[people/michael]]

## Referenced by

- Referenced in [Portless & Qalzy Onboarding Recap and Next Steps](../emails/2026-07-20-portless-qalzy-onboarding-recap-and-next-steps)
- Referenced in [[URGENT] Qalzy orders on hold](../emails/2026-07-27-urgent-qalzy-orders-on-hold)
- Referenced in [Portless RTS Order: Customer Tax ID Required (PBID007771348-1)](../emails/2026-09-15-portless-rts-customs-tax-id-pbid007771348-1)
- Referenced in [Portless Invoices 1085260901 & 1085260825 Marked Paid](../emails/2026-09-12-portless-invoices-paid-1085260901-1085260825)
- Referenced in [Action Needed | QALZY | Shipment Issue | #PBID007771351](../emails/2026-08-08-action-needed-qalzy-shipment-issue-pbid007771351)
- Referenced in [Invitation: Portless sync @ Wed 27 May 2026 1pm - 1:25pm (GMT+3) (michael@qalzy.com)](../emails/2026-05-27-invitation-portless-sync-wed-27-may-2026-1pm-1-25pm-gmt-3-mi)
- Referenced in [OpenBorder: Kickstarter Order Tax Remittance & VAT Reconciliation](../emails/2026-09-10-openborder-kickstarter-vat-tax-update)
- Referenced in [ACTION NEEDED | QALZY | Shipment & Delivery Issues](../emails/2026-08-10-action-needed-qalzy-shipment-delivery-issues)
- Referenced in [Expecting to send Qalzy White tomorrow](../emails/2026-07-20-expecting-to-send-qalzy-white-tomorrow)
- Referenced in [Re: Can I ask about orders PBID007833471, PBID007771348, PBID007753301,...](../emails/2026-08-12-can-i-ask-about-orders-pbid007833471-pbid007771348-pbid00775)
- Referenced in [Portless Customs Issue: Order PBID007752929 Returning to Overseas Warehouse](../emails/2026-09-13-portless-customs-order-return-pbid007752929)
- Referenced in [ACTION NEEDED | QALZY | Shipment Issues](../emails/2026-08-14-action-needed-qalzy-shipment-issues)
- Referenced in [Portless Overdue Invoice #1085260908](../emails/2026-09-15-portless-overdue-invoice-1085260908)
- Referenced in [Portless Orders Status and Account Transition](../emails/2026-09-16-portless-orders-status-and-account-transition)
- Referenced in [Portless Support Updates: Order Reshipment & Wrong Address Escalation](../emails/2026-09-07-portless-order-reshipment-and-address-issues)
- Referenced in [Portless Notice: China Golden Week Deadlines & Inventory Planning](../emails/2026-09-05-portless-golden-week-inventory-replenishment)
- Referenced in [Problems with multiple orders in Greece](../emails/2026-08-14-problems-with-multiple-orders-in-greece)
- Referenced in [Order PBID007833592](../emails/2026-08-13-order-pbid007833592)
- Referenced in [URGENT: Return to sender - Multiple issues with orders without contact info](../emails/2026-08-13-urgent-return-to-sender-multiple-issues-with-orders-without)
- Referenced in [Portless: RTS Reshipment Confirmation & Kickstarter Batch 8](../emails/2026-09-10-portless-order-reshipment-and-kickstarter-batch8)
- Referenced in [Customs Issues | Qalzy](../emails/2026-08-13-customs-issues-qalzy)
- Referenced in [ACTION NEEDED | QALZY | Delivery Issues](../emails/2026-08-14-action-needed-qalzy-delivery-issues)
- Referenced in [Chloe Hu](../people/chloe-hu)
- Referenced in [Harteg Singh](../people/harteg-singh)
- Referenced in [Ryan Torreta](../people/ryan-torreta)
- Referenced in [Qalzy X Portless Bi-Weekly Operations Check-In](../meetings/2026-09-11_Qalzy_X_Portless_Check_In)
- Referenced in [OpenBorder](../companies/openborder)
- Referenced in [[URGENT] Qalzy orders on hold](../emails/2026-07-27-urgent-qalzy-orders-on-hold)
- Referenced in [Portless: RTS Orders Rerouting to Redo & Account Transition](../emails/2026-09-19-portless-redo-rts-transition-and-batch-handling)
- Referenced in [[URGENT] Qalzy orders on hold](../emails/2026-07-27-urgent-qalzy-orders-on-hold)
- Referenced in [[URGENT] Qalzy orders on hold](../emails/2026-07-27-urgent-qalzy-orders-on-hold)
- Referenced in [[URGENT] Qalzy orders on hold](../emails/2026-07-27-urgent-qalzy-orders-on-hold)
- Referenced in [[URGENT] Qalzy orders on hold](../emails/2026-07-27-urgent-qalzy-orders-on-hold)
- Referenced in [Portless Support: Order #2196 (Ray Porter) APO Hold & Address Reroute](../emails/2026-09-21-portless-order-2196-ray-porter-military-apo-hold-and-reroute)
- Referenced in [[URGENT] Qalzy orders on hold](../emails/2026-07-27-urgent-qalzy-orders-on-hold)
- Referenced in [OpenBorder vs. Portless Duty Tariff Reconciliation Update](../emails/2026-09-22-openborder-portless-tariff-billing-reconciliation)
- Referenced in [Portless Invoicing: Overdue Notice (1085260915) & New Invoice Issued (1085260922)](../emails/2026-09-22-portless-invoices-overdue-and-new-issued)
- Referenced in [Intelistyle Standup & Qalzy Creative and Seeding Strategy](../meetings/2026-09-22_Intelistyle_Standup_and_Qalzy_Creative_and_Seeding_Strategy)
- Referenced in [[URGENT] Qalzy orders on hold](../emails/2026-07-27-urgent-qalzy-orders-on-hold)
- Referenced in [Portless: Kickstarter Import Batch 9 & Refund Claims Tracking](../emails/2026-09-23-portless-kickstarter-batch-9-and-refund-spreadsheet)
- Referenced in [Daily Email Summary: 2026-09-23](../emails/2026-09-23_daily_emails)
- Referenced in [OpenBorder: Portless August Duties Reconciliation Investigation](../emails/2026-09-23-openborder-portless-august-duties-investigation)
- Referenced in [Qalzy Operations, Redo Bug, Creative Review & Unit Economics](../meetings/2026-09-23_Qalzy_Operations_Redo_Bug_Creative_Review_and_Unit_Economics)
- Referenced in [Portless: Kickstarter Import Batch 9 Created & Released for Fulfillment](../emails/2026-09-24-portless-kickstarter-batch-9-fulfilled)
- Referenced in [[URGENT] Qalzy orders on hold](../emails/2026-07-27-urgent-qalzy-orders-on-hold)
- Referenced in [Portless: Fulfillment Invoices 1085260915 & 1085260908 Marked Paid](../emails/2026-09-24-portless-invoices-paid-1085260915-1085260908)
- Referenced in [Daily Email Summary: 2026-09-24](../emails/2026-09-24_daily_emails)
- Referenced in [OpenBorder & Portless Billing Error Confirmed & Tariff Reconciliation](../emails/2026-09-25-openborder-portless-billing-error-resolved)
- Referenced in [[URGENT] Qalzy orders on hold](../emails/2026-07-27-urgent-qalzy-orders-on-hold)
- Referenced in [Portless Support Escalations & Bi-Weekly Check-In Scheduling](../emails/2026-09-25-portless-support-orders-and-biweekly-checkin)
- Referenced in [Daily Email Summary: 2026-09-25](../emails/2026-09-25_daily_emails)
- Referenced in [Craig Shaver](../people/craig-shaver)
- Referenced in [[URGENT] Qalzy orders on hold](../emails/2026-07-27-urgent-qalzy-orders-on-hold)
- Referenced in [Daily Email Summary: 2026-09-26](../emails/2026-09-26_daily_emails)
- Referenced in [[URGENT] Qalzy orders on hold](../emails/2026-07-27-urgent-qalzy-orders-on-hold)
- Referenced in [Portless Support: Return-to-Origin vs Destruction Policy (PBID007771348)](../emails/2026-09-26-portless-customs-return-to-origin-pbid007771348)
- Referenced in [OpenBorder & Portless Tariff Billing Dispute & Reconciliation Demand](../emails/2026-09-26-openborder-portless-tariff-reconciliation-dispute)
- Referenced in [[URGENT] Qalzy orders on hold](../emails/2026-07-27-urgent-qalzy-orders-on-hold)
- Referenced in [[URGENT] Qalzy orders on hold](../emails/2026-07-27-urgent-qalzy-orders-on-hold)
- Referenced in [Portless: Delivery Exception Dispute (Order PBID007833566-1) & 60+ Issues Escalation](../emails/2026-09-28-portless-order-pbid007833566-delivery-failure-dispute)
- Referenced in [Portless: Military Order #2196 In Transit & PBID007752619 PODs Delivered](../emails/2026-09-28-portless-order-2196-shipped-and-pbid007752619-pods)
- Referenced in [[URGENT] Qalzy orders on hold](../emails/2026-07-27-urgent-qalzy-orders-on-hold)
- Referenced in [Portless Order Reshipment Inquiry (PBID007753159_1 / Cherokee Fuller)](../emails/2026-09-29-portless-order-pbid007753159-stalled-reshipment)
- Referenced in [Portless Invoices: Overdue Notice & New Weekly Invoice Issued](../emails/2026-09-29-portless-invoices-overdue-and-new-issued)
- Referenced in [[URGENT] Qalzy orders on hold](../emails/2026-07-27-urgent-qalzy-orders-on-hold)
- Referenced in [[URGENT] Qalzy orders on hold](../emails/2026-07-27-urgent-qalzy-orders-on-hold)
- Referenced in [Portless Support: Lost Shipment PBID007752619 & Address Refund Updates](../emails/2026-09-30_Portless_Support_Lost_Order_PBID007752619)
- Referenced in [[URGENT] Qalzy orders on hold](../emails/2026-07-27-urgent-qalzy-orders-on-hold)
- Referenced in [Norway VOEC Registration & Portless / OpenBorder Duty Exclusion](../emails/2026-10-01_OpenBorder_Portless_Norway_VOEC)
- Referenced in [[URGENT] Qalzy orders on hold](../emails/2026-07-27-urgent-qalzy-orders-on-hold)
- Referenced in [Portless Order Operations & Billing Update](../emails/2026-10-03_Portless_Order_Updates_and_Cancellations)
- Referenced in [[URGENT] Qalzy orders on hold](../emails/2026-07-27-urgent-qalzy-orders-on-hold)
- Referenced in [[URGENT] Qalzy orders on hold](../emails/2026-07-27-urgent-qalzy-orders-on-hold)
- Referenced in [[URGENT] Qalzy orders on hold](../emails/2026-07-27-urgent-qalzy-orders-on-hold)
- Referenced in [[URGENT] Qalzy orders on hold](../emails/2026-07-27-urgent-qalzy-orders-on-hold)
- Referenced in [Logistics & Supply Chain: Portless Invoices, Kickstarter Import 10 & Customs Delivery](../emails/2026-10-06_Portless_Invoices_and_Delivery_Fulfillment)
- Referenced in [[URGENT] Qalzy orders on hold](../emails/2026-07-27-urgent-qalzy-orders-on-hold)
- Referenced in [[URGENT] Qalzy orders on hold](../emails/2026-07-27-urgent-qalzy-orders-on-hold)
- Referenced in [Daily Email Summary: 2026-10-08](../emails/2026-10-08_daily_emails)
- Referenced in [Openborder & Portless: New €2 EU Union Handling Fee Effective Nov 1, 2026](../emails/2026-10-08_Openborder_and_Portless_EU_Handling_Fee_Notice)
- Referenced in [Portless: US Fulfillment Transition & Bulk Freight Modeling](../emails/2026-10-08_Portless_US_Warehouse_Transition_Modeling)
- Referenced in [Intelistyle Standup & Qalzy Operations: Redo Unlisted SKU, US 3PL Modeling, Awin Affiliate, and PDP CRO](../meetings/2026-10-08_Intelistyle_Standup_and_Qalzy_Operations)
- Referenced in [[URGENT] Qalzy orders on hold](../emails/2026-07-27-urgent-qalzy-orders-on-hold)
- Referenced in [Portless: Urgent Escalation for Norway VOEC Declared Values](../emails/2026-10-09_Portless_Norway_VOEC_Declared_Value_Escalation)
- Referenced in [Intelistyle Standup & Qalzy Operations: Ad Budget Scaling, Case Inventory Air Freight, Landing Page CRO, and Onboarding Education](../meetings/2026-10-09_Intelistyle_Standup_and_Qalzy_Operations)
- Referenced in [Portless: Confirmation of Declared Values for Norway VOEC Orders](../emails/2026-10-10_Portless_Norway_VOEC_Declared_Value_Confirmation)
- Referenced in [Daily Email Summary: 2026-10-10](../emails/2026-10-10_daily_emails)
- Referenced in [[URGENT] Qalzy orders on hold](../emails/2026-07-27-urgent-qalzy-orders-on-hold)
- Referenced in [[URGENT] Qalzy orders on hold](../emails/2026-07-27-urgent-qalzy-orders-on-hold)
- Referenced in [Portless: Updated Tracking for Order PBID007752595](../emails/2026-10-11_Portless_Order_PBID007752595_Reshipment_Tracking)
- Referenced in [Portless: Norway VOEC Declared Value VAT Inclusivity Query](../emails/2026-10-11_Portless_Norway_VOEC_VAT_Inquiry)
- Referenced in [Qalzy Product SKUs and HS Codes](../Qalzy_SKUs_and_HS_Codes.md)
- Referenced in [[URGENT] Qalzy orders on hold](../emails/2026-07-27-urgent-qalzy-orders-on-hold)
- Referenced in [Portless: Wholesale Freight & Pallet Specification Quote for Kuwait (250 Units)](../emails/2026-10-12_Portless_Wholesale_Pallet_Freight_Quote_Kuwait)
- Referenced in [[URGENT] Qalzy orders on hold](../emails/2026-07-27-urgent-qalzy-orders-on-hold)
- Referenced in [Portless: Order PBID007833475 Customs Clearance & HS Code Resolution](../emails/2026-10-12_Portless_Order_PBID007833475_Customs_HS_Codes)
- Referenced in [Qalzy <> Mahdi Aldashti: Kuwait Distribution Wholesale Agreement & Product Feedback](../meetings/2026-10-12_Mahdi_Aldashti_Kuwait_Distribution_and_Product_Feedback)
- Referenced in [Portless: Kuwait Wholesale Pallet Freight & Specs Status Update](../emails/2026-10-13_Portless_Kuwait_Pallet_Freight_Ryan_Update)
- Referenced in [[URGENT] Qalzy orders on hold](../emails/2026-07-27-urgent-qalzy-orders-on-hold)
- Referenced in [Portless: Overdue Refund Processing Escalation](../emails/2026-10-13_Portless_Refunds_Followup_Kostas)
- Referenced in [Portless: Order PBID007833475 Reshipment & Validated HS Codes](../emails/2026-10-13_Portless_Order_PBID007833475_Reshipment_and_Validated_HS_Codes)
- Referenced in [Portless: Invoice 1085261013 Issued ($3,169.55)](../emails/2026-10-13_Portless_Invoice_1085261013)
- Referenced in [Tine (Portless)](../people/tine-portless)
- Referenced in [[URGENT] Qalzy orders on hold](../emails/2026-07-27-urgent-qalzy-orders-on-hold)
- Referenced in [[URGENT] Qalzy orders on hold](../emails/2026-07-27-urgent-qalzy-orders-on-hold)
- Referenced in [Portless Logistics Escalation: Norway Order Tax Debt Collection & Resolution Proposal](../emails/2026-10-14_Portless_Norway_Tax_Debt_Collection_Escalation)
- Referenced in [Portless Billings: Norway Orders Declared Value & VOEC VAT Filing Ultimatum](../emails/2026-10-14_Portless_Norway_VOEC_VAT_Ultimatum)
- Referenced in [[URGENT] Qalzy orders on hold](../emails/2026-07-27-urgent-qalzy-orders-on-hold)
- Referenced in [Portless Logistics: Sweden Delivery Dispatch, US Palletizing Freight, and Order Holds](../emails/2026-10-15_Portless_Logistics_Sweden_Order_Shipped_and_US_Pallet_Freight)
- Referenced in [[URGENT] Qalzy orders on hold](../emails/2026-07-27-urgent-qalzy-orders-on-hold)
- Referenced in [[URGENT] Qalzy orders on hold](../emails/2026-07-27-urgent-qalzy-orders-on-hold)
- Referenced in [Portless: US Pallet Freight Quote Follow-up](../emails/2026-10-16_Portless_US_Pallet_Freight_Followup)
- Referenced in [Qalzy Corporate and Tax Details](../Qalzy_Corporate_and_Tax_Details.md)
- Referenced in [[URGENT] Qalzy orders on hold](../emails/2026-07-27-urgent-qalzy-orders-on-hold)
- Referenced in [[URGENT] Qalzy orders on hold](../emails/2026-07-27-urgent-qalzy-orders-on-hold)
- Referenced in [Portless: Order #2457 Cancellation Successfully Intercepted](../emails/2026-10-17_Portless_Order_2457_Cancellation_Confirmed)
- Referenced in [[URGENT] Qalzy orders on hold](../emails/2026-07-27-urgent-qalzy-orders-on-hold)
- Referenced in [[URGENT] Qalzy orders on hold](../emails/2026-07-27-urgent-qalzy-orders-on-hold)
- Referenced in [Portless: US Bulk Freight & Palletization Quote for KEC Inventory (4,200 Units)](../emails/2026-10-18_Portless_US_Freight_Palletization_Quote)
- Referenced in [Portless: Order #2474 SKU Adjustment and Fulfillment Release](../emails/2026-10-18_Portless_Order_2474_White_SKU_Removal)
- Referenced in [Jay](../people/jay-portless)
- Referenced in [[URGENT] Qalzy orders on hold](../emails/2026-07-27-urgent-qalzy-orders-on-hold)
- Referenced in [Portless: Customer Order Refund Status (6 Pending Duties/Taxes)](../emails/2026-10-19_Portless_Refund_Status_Update_6_Pending)
- Referenced in [Portless: Weekly Invoices & SLA Fulfillment Breach (#2468)](../emails/2026-10-20_Portless_Invoices_and_Fulfillment_SLA_Breach)
- Referenced in [[URGENT] Qalzy orders on hold](../emails/2026-07-27-urgent-qalzy-orders-on-hold)
- Referenced in [[URGENT] Qalzy orders on hold](../emails/2026-07-27-urgent-qalzy-orders-on-hold)
- Referenced in [[URGENT] Qalzy orders on hold](../emails/2026-07-27-urgent-qalzy-orders-on-hold)
- Referenced in [[URGENT] Qalzy orders on hold](../emails/2026-07-27-urgent-qalzy-orders-on-hold)
- Referenced in [[URGENT] Qalzy orders on hold](../emails/2026-07-27-urgent-qalzy-orders-on-hold)
- Referenced in [[URGENT] Qalzy orders on hold](../emails/2026-07-27-urgent-qalzy-orders-on-hold)
- Referenced in [Portless: Bulk Stock Palletization & Warehouse Pickup Coordination](../emails/2026-10-23_Portless_Stock_Palletization_and_Warehouse_Coordination)
- Referenced in [[URGENT] Qalzy orders on hold](../emails/2026-07-27-urgent-qalzy-orders-on-hold)
- Referenced in [Portless: Customs Return to Sender & Redelivery Disputes](../emails/2026-10-24_Portless_Customs_Return_and_Redelivery_Disputes)
- Referenced in [[URGENT] Qalzy orders on hold](../emails/2026-07-27-urgent-qalzy-orders-on-hold)
- Referenced in [Portless: Brand Authorization Letter for Air Carriers & Customs](../emails/2026-10-24_Portless_Brand_Authorization_Letter)

<!-- timeline -->

<!-- gbrain:materialized v1 d905b56ae28e -->
- **2026-08-21** | extract-timeline-from-meetings:meetings/2026-08-21_qalzy_check_in — Discussed in Qalzy Check in
<!-- gbrain:materialized v1 4caa9631b23a -->
- **2026-08-24** | extract-timeline-from-meetings:meetings/2026-08-24_qalzy_x_portless_check_in — Discussed in Qalzy X Portless Check In
<!-- gbrain:materialized v1 6a7925b7658c -->
- **2026-08-26** | extract-timeline-from-meetings:meetings/2026-08-26_qalzy_x_portless_sync — Discussed in Qalzy x Portless Sync
<!-- gbrain:materialized v1 bae0edd27eb4 -->
- **2026-08-31** | extract-timeline-from-meetings:meetings/2026-08-31_qalzy_x_portless_check_in — Discussed in Qalzy X Portless Check In
<!-- gbrain:materialized v1 5d00b0ae2ea9 -->
- **2026-09-01** | extract-timeline-from-meetings:meetings/2026-09-01_qalzy_x_portless_check_in — Discussed in Qalzy_X_Portless_Check_In
<!-- gbrain:materialized v1 db153560ad55 -->
- **2026-09-02** | extract-timeline-from-meetings:meetings/2026-09-02_impromptu_google_meet_meeting_4 — Discussed in Impromptu Google Meet Meeting
<!-- gbrain:materialized v1 4a17d3dd7431 -->
- **2026-09-02** | extract-timeline-from-meetings:meetings/2026-09-02_qalzy_x_portless_check_in — Discussed in Qalzy X Portless Check In
<!-- gbrain:materialized v1 0a24d186b5c4 -->
- **2026-09-11** | extract-timeline-from-meetings:meetings/2026-09-11_qalzy_x_portless_check_in — Discussed in Qalzy X Portless Bi-Weekly Operations Check-In
<!-- gbrain:materialized v1 ff44226487cc -->
- **2026-09-17** | extract-timeline-from-meetings:meetings/2026-09-17_intelistyle_standup_and_qalzy_operations_strategy — Discussed in Intelistyle Daily Standup & Qalzy Operations and Strategy
<!-- gbrain:materialized v1 0d4579ee7bdc -->
- **2026-09-22** | extract-timeline-from-meetings:meetings/2026-09-22_intelistyle_standup_and_qalzy_creative_and_seeding_strategy — Discussed in Intelistyle Standup & Qalzy Creative and Seeding Strategy
<!-- gbrain:materialized v1 123c35015e29 -->
- **2026-09-23** | extract-timeline-from-meetings:meetings/2026-09-23_qalzy_operations_redo_bug_creative_review_and_unit_economics — Discussed in Qalzy Operations, Redo Bug, Creative Review & Unit Economics
<!-- gbrain:materialized v1 57023e110d23 -->
- **2026-10-07** | extract-timeline-from-meetings:meetings/2026-10-07_spg_x_qalzy_weekly_call — Discussed in SPG x Qalzy: Creative Persona Matrix, PDP Conversion Optimization, Ad Budget Scaling, and 3PL Logistics
<!-- gbrain:materialized v1 e6102915cd7f -->
- **2026-10-08** | extract-timeline-from-meetings:meetings/2026-10-08_intelistyle_standup_and_qalzy_operations — Discussed in Intelistyle Standup & Qalzy Operations: Redo Unlisted SKU, US 3PL Modeling, Awin Affiliate, and PDP CRO
<!-- gbrain:materialized v1 e8ce3712fc29 -->
- **2026-10-09** | extract-timeline-from-meetings:meetings/2026-10-09_intelistyle_standup_and_qalzy_operations — Discussed in Intelistyle Standup & Qalzy Operations: Ad Budget Scaling, Case Inventory Air Freight, Landing Page CRO, and Onboarding Education
<!-- gbrain:materialized v1 9592538152bc -->
- **2026-10-12** | extract-timeline-from-meetings:meetings/2026-10-12_mahdi_aldashti_kuwait_distribution_and_product_feedback — Discussed in Qalzy <> Mahdi Aldashti: Kuwait Distribution Wholesale Agreement & Product Feedback
<!-- gbrain:materialized v1 d8055cd24eef -->
- **2026-10-12** | extract-timeline-from-meetings:meetings/2026-10-12_qalzy_monthly_update_and_growth_targets — Discussed in Qalzy Monthly Advisory & Board Update: Performance Metrics and Next-Phase Targets
<!-- gbrain:materialized v1 7d89f4c24e33 -->
- **2026-10-14** | extract-timeline-from-meetings:meetings/2026-10-14_harvard_vcg_sourcing_meeting_mila_huang — Discussed in Harvard Undergraduate Venture Capital Group (VCG) Sourcing Call: Mila Huang
<!-- gbrain:materialized v1 2dabeb7d60bf -->
- **2026-10-14** | extract-timeline-from-meetings:meetings/2026-10-14_intelistyle_standup_and_qalzy_ab_test_planning — Discussed in Intelistyle Daily Standup & Qalzy CRO A/B Test Planning
<!-- gbrain:materialized v1 68742676cc92 -->
- **2026-10-15** | extract-timeline-from-meetings:meetings/2026-10-15_spg_x_qalzy_weekly_call — Discussed in SPG x Qalzy Weekly Call: US 3PL Transition, Meta Spend Throttling, and Accuracy Positioning
<!-- gbrain:materialized v1 c1ace6650b23 -->
- **2026-10-19** | extract-timeline-from-meetings:meetings/2026-10-19_intelistyle_standup_and_qalzy_operations — Discussed in Intelistyle Standup & Qalzy Operations
<!-- gbrain:materialized v1 32e3e08755b0 -->
- **2026-10-20** | extract-timeline-from-meetings:meetings/2026-10-20_qalzy_supply_chain_ab_test_and_influencer_content_strategy — Discussed in Qalzy Supply Chain, A/B Test & Influencer Content Strategy
