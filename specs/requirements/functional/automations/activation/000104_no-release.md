---
id: "000104"
title: An automation starts without a release
kind: functional
status: approved
owner: frederikbeimgraben
updated: 2026-12-02
implementation: null
scope:
  - backend
---

# An automation starts without a release

A user with `automations.write` must be able to make, edit, activate and stop an automation. An automation must not need a release (spec 000033).

Reason: The owner decided that the author of an automation activates it.

Test: An API test.
