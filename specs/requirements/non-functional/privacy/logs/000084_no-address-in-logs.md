---
id: "000084"
title: Logs and audit entries contain no mail address
kind: non-functional
status: draft
owner: LuigiCaracho
updated: 2026-12-01
implementation: null
scope:
  - backend
---

# Logs and audit entries contain no mail address

A log line and an audit entry must not contain a mail address of a subscriber.

Reason: Logs live longer than the data of a deleted subscriber.

Test: A test of the log output.
