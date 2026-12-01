---
id: "000066"
title: A deletion keeps the global suppression
kind: functional
status: draft
owner: LuigiCaracho
updated: 2026-12-01
implementation: null
scope:
  - backend
---

# A deletion keeps the global suppression

A deletion of a subscriber must not remove its address from the global suppression list.

Reason: A new subscriber with a dead address must not get mail again (spec 000006).

Test: A test.
