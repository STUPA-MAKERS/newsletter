---
id: "000216"
title: The key for the credentials comes from an environment variable
kind: non-functional
status: approved
owner: frederikbeimgraben
updated: 2026-12-06
implementation: null
scope:
  - backend
---

# The key for the credentials comes from an environment variable

The platform must read the key for the encrypted credentials from an environment variable (spec 000081, 000152).

Reason: All configuration comes from environment variables (spec 000215).

Test: Review.
