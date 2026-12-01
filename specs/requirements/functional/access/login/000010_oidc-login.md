---
id: "000010"
title: A user logs in through OIDC
kind: functional
status: draft
owner: LuigiCaracho
updated: 2026-12-01
implementation: null
scope:
  - backend
  - frontend
---

# A user logs in through OIDC

A user is a person who works in the platform. Each user must log in through an OIDC provider. The platform must not store passwords.

Reason: Each user already has an OIDC account (spec 000002).

Test: Review: the database has no password column.
