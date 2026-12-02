---
id: "000008"
title: A subscriber belongs to one tenant
kind: functional
status: draft
owner: LuigiCaracho
updated: 2026-12-01
implementation: null
scope:
  - backend
---

# A subscriber belongs to one tenant

A subscriber must belong to exactly one tenant. The same address in two tenants must be two subscribers.

Reason: A tenant must not see the subscriptions of a different tenant.

Test: A database constraint: each subscriber has one tenant.
