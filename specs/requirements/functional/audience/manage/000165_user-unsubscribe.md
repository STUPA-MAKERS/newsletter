---
id: "000165"
title: A user ends a subscription
kind: functional
status: approved
owner: frederikbeimgraben
updated: 2026-12-03
implementation: null
scope:
  - backend
---

# A user ends a subscription

A user with `subscribers.write` must be able to end the subscription of a subscriber to a list. The audit entry must name the user and the ID of the subscriber (spec 000091).

Reason: Many subscribers ask by mail for an unsubscribe. A user must be able to do it for them.

Test: An API test with and without `subscribers.write`, and a check of the audit entry.
