---
id: "000013"
title: Every user holds the member role
kind: functional
status: draft
owner: LuigiCaracho
updated: 2026-12-01
implementation: null
scope:
  - backend
---

# Every user holds the member role

Every user must hold the global role `member`. A user must not delete the role `member`.

Reason: A user must log in before a tenant role exists.

Test: An API test: a new login holds `member`.
