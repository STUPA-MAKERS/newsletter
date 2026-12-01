---
id: "000075"
title: An agent token has a scope and a lifetime
kind: functional
status: draft
owner: LuigiCaracho
updated: 2026-12-01
implementation: null
scope:
  - backend
---

# An agent token has a scope and a lifetime

An agent token must have a scope and an end time. The scope limits each permission of the person.

Reason: A lost token must give little access for a short time.

Test: An API test with an expired token.
