---
id: "000048"
title: The tenant owner sets the send rate
kind: functional
status: draft
owner: LuigiCaracho
updated: 2026-12-01
implementation: null
scope:
  - backend
  - frontend
---

# The tenant owner sets the send rate

A person with `mail.account` must set the largest number of mails per hour for the SMTP account of the tenant.

Reason: Each mail server has its own limit.

Test: A test of the send queue.
