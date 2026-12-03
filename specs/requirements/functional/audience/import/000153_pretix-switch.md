---
id: "000153"
title: A user switches on the import of a pretix event
kind: functional
status: approved
owner: frederikbeimgraben
updated: 2026-12-03
implementation: null
scope:
  - backend
---

# A user switches on the import of a pretix event

A user with `subscribers.import` must be able to switch on the import of a pretix event and choose its target list. The platform must import only the attendees of events that a user switched on.

Reason: Not each event belongs to the newsletter. An import that a user did not switch on sends confirm mails that nobody wants.

Test: A test with one event switched on and one event switched off.
