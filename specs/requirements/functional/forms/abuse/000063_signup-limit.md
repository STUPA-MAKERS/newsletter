---
id: "000063"
title: The signup form limits requests
kind: functional
status: draft
owner: LuigiCaracho
updated: 2026-12-01
implementation: null
scope:
  - backend
---

# The signup form limits requests

The signup form must reject requests above the limit that the platform admin sets.

Reason: A bot must not send confirm mails to many strange addresses.

Test: A test above the limit.
