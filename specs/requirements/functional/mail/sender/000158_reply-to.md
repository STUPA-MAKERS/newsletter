---
id: "000158"
title: Replies go to the mail account
kind: functional
status: approved
owner: frederikbeimgraben
updated: 2026-12-03
implementation: null
scope:
  - backend
---

# Replies go to the mail account

Each mail of a tenant must use the address of the mail account of the tenant as its reply address. A tenant must not set a different reply address.

Reason: The inbox reads the replies from the mail account (spec 000097). A reply to a different address does not get to the inbox.

Test: A test of the headers of the rendered mail.
