---
id: "000166"
title: A user deletes the data of a subscriber
kind: functional
status: approved
owner: frederikbeimgraben
updated: 2026-12-03
implementation: null
scope:
  - backend
---

# A user deletes the data of a subscriber

A user with `subscribers.delete` must be able to delete all data of a subscriber. The delete must have the same result as the delete by the subscriber (spec 000065, 000066).

Reason: Many subscribers send a GDPR request by mail. A delete cannot be undone, so it has its own permission.

Test: An API test with and without `subscribers.delete`: the data is gone, and the global suppression stays.
