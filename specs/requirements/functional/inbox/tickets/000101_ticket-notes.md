---
id: "000101"
title: A ticket has internal notes
kind: functional
status: approved
owner: frederikbeimgraben
updated: 2026-12-02
implementation: null
scope:
  - backend
---

# A ticket has internal notes

A user with `inbox.write` must be able to add a note to a ticket. The platform must not send a note to the subscriber.

Reason: The team shares information about a ticket without a reply to the subscriber.

Test: An API test: an answer after a note does not contain the note.
