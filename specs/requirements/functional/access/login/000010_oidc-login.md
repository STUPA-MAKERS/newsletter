---
id: "000010"
title: Every person logs in through OIDC
kind: functional
status: draft
owner: LuigiCaracho
updated: 2026-12-01
implementation: null
scope:
  - backend
  - frontend
---

# Every person logs in through OIDC

Every person must log in through an OIDC provider. The platform must not store passwords of persons.

Reason: Each person already has an OIDC account (spec 000002).

Test: Review: the database has no password column for persons.
