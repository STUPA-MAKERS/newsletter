---
id: "000077"
title: Each write makes a chained audit entry
kind: functional
status: draft
owner: LuigiCaracho
updated: 2026-12-01
implementation: null
scope:
  - backend
---

# Each write makes a chained audit entry

Each write must make an audit entry that contains the hash of the entry before it.

Reason: A change of an old entry must break the chain.

Test: A test of the chain check.
