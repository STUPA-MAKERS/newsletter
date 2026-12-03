---
id: "000147"
title: An active campaign blocks the deletion of its list
kind: functional
status: approved
owner: frederikbeimgraben
updated: 2026-12-03
implementation: null
scope:
  - backend
---

# An active campaign blocks the deletion of its list

The platform must reject the deletion of a list when a campaign in the state `released`, `scheduled`, `sending` or `paused` uses the list (spec 000093).

Reason: A send to a deleted list has no defined result. The user must first change the campaign.

Test: An API test for each of the four states gets status 409. A test with a campaign in `draft` or `sent` passes.
