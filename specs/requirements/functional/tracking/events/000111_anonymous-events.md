---
id: "000111"
title: A tracking event has no link to the subscriber
kind: functional
status: approved
owner: frederikbeimgraben
updated: 2026-12-02
implementation: null
scope:
  - backend
---

# A tracking event has no link to the subscriber

The platform must store each open and each click as one event with the campaign, the link and the time. An event must not have a link to the subscriber.

Reason: The statistics must not show what one subscriber reads.

Test: Review of the data model and a test of the stored event.
