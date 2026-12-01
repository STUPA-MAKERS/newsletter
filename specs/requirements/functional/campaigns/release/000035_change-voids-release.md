---
id: "000035"
title: A change after the release removes the release
kind: functional
status: draft
owner: LuigiCaracho
updated: 2026-12-01
implementation: null
scope:
  - backend
---

# A change after the release removes the release

A change of the rendered mail, the lists or the segment must remove the release. A signup or an unsubscribe must not remove it.

Reason: A released mail must be the mail that the subscribers get (spec 000034). The subscribers of a list change all the time, so a release that depends on them never holds.

Test: A test: an edit after the release sets the campaign back to draft. A new signup after the release does not.
