---
type: note
title: >-
  Platform Technical Deadlines: Triple Whale API (Jan 11) & Fin Messenger JWT
  Security (Feb 22)
date: '2026-12-16'
---

# Platform Technical Deadlines: Triple Whale API & Fin Messenger Security

**Date:** 2026-12-16  
**Relevant To:** [[people/michael-michelis]], [[people/kostas-koukoravas]]

## 1. Triple Whale Free-Plan API Access Removal
- **Source:** Triple Whale (`founders-dash@triplewhale.com`), received Dec 15, 2026 (`22:36 UTC`).
- **Deadline:** **January 11, 2027**.
- **Impact:** API access will no longer be included in Triple Whale's free plan. All API keys connected to Qalzy's shop will be revoked on Jan 11, and requests using them will stop working.
- **Action Required:** Verify whether Qalzy is on a free or paid plan and audit any scripts, dashboards, or AI/MCP integrations using Triple Whale API keys before Jan 11, 2027.

## 2. Fin / Intercom Messenger Security (Signed JWT Requirement)
- **Source:** Fin Security (`security@fin.ai`), received Dec 16, 2026 (`17:57 UTC`, UNREAD).
- **Deadline:** **February 22, 2027**.
- **Scope:** Affects Qalzy's Fin workspace across **website, iOS app, and Android app** Messenger installations.
- **Impact:** Fin/Intercom will require enforcing Messenger Security via server-generated signed JWTs to verify logged-in customer identities. Without it, Messenger will stop working as it does today (and currently allows email/user-ID spoofing to view 14 days of conversations or trigger Data Connectors).
- **Reference:** https://www.intercom.com/help/en/articles/10589769-authenticating-users-in-the-messenger-with-json-web-tokens-jwts
- **Action Required:** Schedule backend + web/iOS/Android JWT signing implementation well ahead of Feb 22, 2027.
