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

A change of the rendered mail or of the recipient count must remove the release.

Reason: A released mail must be the mail that the subscribers get (spec 000034).

Test: A test: an edit after the release sets the campaign back to draft.
