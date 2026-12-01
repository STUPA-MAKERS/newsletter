---
id: "000046"
title: A hard bounce or a complaint blocks the address for all tenants
kind: functional
status: draft
owner: LuigiCaracho
updated: 2026-12-01
implementation: null
scope:
  - backend
---

# A hard bounce or a complaint blocks the address for all tenants

After a hard bounce or a complaint, the platform must not send a campaign mail to that address from any tenant.

Reason: A dead address hurts the reputation of each sender (spec 000006).

Test: A test of the send queue.
