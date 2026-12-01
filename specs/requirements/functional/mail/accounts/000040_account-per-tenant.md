---
id: "000040"
title: The tenant owner stores the mail accounts
kind: functional
status: draft
owner: LuigiCaracho
updated: 2026-12-01
implementation: null
scope:
  - backend
  - frontend
---

# The tenant owner stores the mail accounts

A person with `mail.account` must be able to store the SMTP account and the IMAP account of the tenant.

Reason: Each tenant sends through its own mail account (spec 000004).

Test: An API test.
