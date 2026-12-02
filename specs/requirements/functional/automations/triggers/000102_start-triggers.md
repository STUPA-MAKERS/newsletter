---
id: "000102"
title: An automation starts on a subscription, a tag or a pretix event date
kind: functional
status: approved
owner: frederikbeimgraben
updated: 2026-12-02
implementation: null
scope:
  - backend
---

# An automation starts on a subscription, a tag or a pretix event date

An automation must start for a subscriber on one of these triggers:

- A subscription of the subscriber to a list becomes active (spec 000023).
- A user or a rule sets a tag on the subscriber.
- A time before or after the date of a pretix event, for each subscriber with the tag of the event (spec 000026).

Reason: A tenant sends a welcome series and reminders for events without a manual send.

Test: A test of each trigger.
