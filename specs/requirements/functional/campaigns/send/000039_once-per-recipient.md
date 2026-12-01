---
id: "000039"
title: A subscriber gets each campaign one time
kind: functional
status: draft
owner: LuigiCaracho
updated: 2026-12-01
implementation: null
scope:
  - backend
---

# A subscriber gets each campaign one time

The send queue must send a campaign at most one time to each subscriber, also after a restart.

Reason: A crash during a send must not send the mail two times.

Test: A test: a restart during a send gives no second mail.
