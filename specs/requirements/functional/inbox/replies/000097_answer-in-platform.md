---
id: "000097"
title: A user answers a ticket in the platform
kind: functional
status: approved
owner: frederikbeimgraben
updated: 2026-12-02
implementation: null
scope:
  - backend
---

# A user answers a ticket in the platform

A user with `inbox.reply` must be able to answer a ticket in the platform. The platform must send the answer through the mail account of the tenant (spec 000040).

Reason: The user answers with the context of the ticket and with the sender address of the tenant.

Test: An API test with a test SMTP server.
