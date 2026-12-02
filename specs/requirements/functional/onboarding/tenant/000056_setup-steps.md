---
id: "000056"
title: A new tenant completes the setup before the first send
kind: functional
status: draft
owner: LuigiCaracho
updated: 2026-12-01
implementation: null
scope:
  - backend
  - frontend
---

# A new tenant completes the setup before the first send

The platform must not send a campaign of a tenant before the mail accounts, the imprint and the consent text exist.

Reason: A mail without these parts is not legal or does not arrive.

Test: An API test.
