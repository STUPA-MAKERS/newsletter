---
id: "000013"
title: Every person holds the member role
kind: functional
status: draft
owner: LuigiCaracho
updated: 2026-12-01
implementation: null
scope:
  - backend
---

# Every person holds the member role

Every person must hold the global role `member`. A person must not delete the role `member`.

Reason: A person must log in before a tenant role exists.

Test: An API test: a new login holds `member`.
