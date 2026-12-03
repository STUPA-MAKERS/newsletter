---
id: "000146"
title: A deletion of a list ends its subscriptions
kind: functional
status: approved
owner: frederikbeimgraben
updated: 2026-12-03
implementation: null
scope:
  - backend
---

# A deletion of a list ends its subscriptions

A user with `lists.write` must be able to delete a list. The deletion must end each active subscription of the list. The platform must keep the proof of each consent (spec 000024).

Reason: A tenant must be able to delete a list that it does not use. A consent stays a proof after its subscription ends.

Test: An API test: after the deletion, the former subscribers of the list get no campaign of the list, and each consent proof stays.
