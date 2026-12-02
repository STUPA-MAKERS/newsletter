---
id: "000012"
title: The admin role has every global permission
kind: functional
status: draft
owner: LuigiCaracho
updated: 2026-12-01
implementation: null
scope:
  - backend
---

# The admin role has every global permission

The global role `admin` must have every global permission. It must also have every tenant permission in each tenant. A user must not edit or delete it.

Reason: A platform needs one role that can repair each setting, also the data of a tenant.

Test: An API test: an edit of `admin` gets status 409.
