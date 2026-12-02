---
id: "000142"
title: A user changes the fields of a subscriber
kind: functional
status: approved
owner: frederikbeimgraben
updated: 2026-12-02
implementation: null
scope:
  - backend
---

# A user changes the fields of a subscriber

A user with `subscribers.write` must be able to change the name, the language and each field value of a subscriber of the tenant.

Reason: The team must do a correction that a subscriber asks for by mail or in a ticket.

Test: An API test with and without `subscribers.write`.
