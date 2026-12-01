---
id: "000043"
title: The platform tests a mail account before it saves it
kind: functional
status: draft
owner: LuigiCaracho
updated: 2026-12-01
implementation: null
scope:
  - backend
  - frontend
---

# The platform tests a mail account before it saves it

The platform must test the SMTP and the IMAP login before it saves a mail account.

Reason: A wrong account stops each send.

Test: An API test with a wrong password.
