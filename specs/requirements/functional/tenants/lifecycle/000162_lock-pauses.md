---
id: "000162"
title: The lock pauses the campaigns of the tenant
kind: functional
status: approved
owner: frederikbeimgraben
updated: 2026-12-03
implementation: null
scope:
  - backend
---

# The lock pauses the campaigns of the tenant

The lock of a tenant must set each scheduled campaign and each campaign in the send to `paused` (spec 000093, 000159). After an undo, the campaigns must stay `paused`. A user with `campaign.release` must continue each campaign.

Reason: After up to 30 days, a campaign can be out of date. A person decides if it still goes out.

Test: A test: after the lock and after the undo, a scheduled campaign and a campaign in the send have the state `paused`.
