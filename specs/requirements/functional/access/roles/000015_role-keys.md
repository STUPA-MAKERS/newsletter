---
id: "000015"
title: Role keys are fixed lower case
kind: functional
status: draft
owner: LuigiCaracho
updated: 2026-12-01
implementation: null
scope:
  - backend
---

# Role keys are fixed lower case

A role key must match `^[a-z][a-z0-9_]*$`. A role key must not change.

Reason: A group mapping and the audit refer to the key.

Test: A schema test.
