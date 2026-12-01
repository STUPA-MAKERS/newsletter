---
id: "000009"
title: A tenant permission reads only its own tenant
kind: functional
status: draft
owner: LuigiCaracho
updated: 2026-12-01
implementation: null
scope:
  - backend
---

# A tenant permission reads only its own tenant

A tenant permission must give access only to the data of its own tenant.

Reason: Tenants are separate organizations.

Test: An API test: a user with a tenant role only in tenant A gets status 404 for a subscriber of tenant B.
