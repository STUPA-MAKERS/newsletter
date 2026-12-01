---
id: "000045"
title: An unsubscribe does not change a different tenant
kind: functional
status: draft
owner: LuigiCaracho
updated: 2026-12-01
implementation: null
scope:
  - backend
---

# An unsubscribe does not change a different tenant

An unsubscribe must not change a subscription of a different tenant.

Reason: A consent is per tenant (spec 000006).

Test: A test with one address in two tenants.
