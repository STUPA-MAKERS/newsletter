---
id: "000049"
title: The platform finds bounces in the IMAP mailbox
kind: functional
status: draft
owner: LuigiCaracho
updated: 2026-12-01
implementation: null
scope:
  - backend
---

# The platform finds bounces in the IMAP mailbox

The platform must find bounce mails in the IMAP mailbox of the tenant and mark the address of each hard bounce.

Reason: Bounces arrive in the same mailbox as replies.

Test: A test with sample bounce mails.
