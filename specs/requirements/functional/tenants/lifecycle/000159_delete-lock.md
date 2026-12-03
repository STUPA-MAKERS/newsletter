---
id: "000159"
title: A delete locks the tenant for 30 days
kind: functional
status: approved
owner: frederikbeimgraben
updated: 2026-12-03
implementation: null
scope:
  - backend
---

# A delete locks the tenant for 30 days

A user with `tenant.delete` must be able to delete a tenant. The delete must lock the tenant at once. A locked tenant must not send mails. Its users must not log in to it. After 30 days, the platform must delete all data of the tenant.

Reason: The lock protects against a delete by mistake. The final delete keeps no data longer than necessary.

Test: A test with a clock: the delete locks the tenant at once, and the tenant has no data after 30 days.
