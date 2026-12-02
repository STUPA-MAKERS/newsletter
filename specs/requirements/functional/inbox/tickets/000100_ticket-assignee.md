---
id: "000100"
title: A ticket has at most one assigned user
kind: functional
status: approved
owner: frederikbeimgraben
updated: 2026-12-02
implementation: null
scope:
  - backend
---

# A ticket has at most one assigned user

A user with `inbox.write` must be able to assign a ticket to one user of the tenant. A ticket must have at most one assigned user.

Reason: Two users must not answer the same ticket.

Test: An API test.
