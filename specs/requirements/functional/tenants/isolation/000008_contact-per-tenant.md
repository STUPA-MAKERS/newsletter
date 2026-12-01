---
id: "000008"
title: A contact belongs to one tenant
kind: functional
status: draft
owner: LuigiCaracho
updated: 2026-12-01
implementation: null
scope:
  - backend
---

# A contact belongs to one tenant

A contact must belong to exactly one tenant. The same address in two tenants must be two contacts.

Reason: A tenant must not see the subscriptions of a different tenant.

Test: A database constraint: each contact has one tenant.
