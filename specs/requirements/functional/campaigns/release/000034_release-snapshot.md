---
id: "000034"
title: A release applies to the rendered snapshot
kind: functional
status: draft
owner: LuigiCaracho
updated: 2026-12-01
implementation: null
scope:
  - backend
---

# A release applies to the rendered snapshot

A release must apply to the rendered mail, the lists and the segment at the time of the release. It must not apply to the recipient count.

Reason: Data in the template can change after the review.

Test: Review.
