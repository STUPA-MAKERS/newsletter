---
id: "000025"
title: The pretix import takes only orders with newsletter consent
kind: functional
status: draft
owner: LuigiCaracho
updated: 2026-12-01
implementation: null
scope:
  - backend
---

# The pretix import takes only orders with newsletter consent

The pretix import must take only the attendees who gave the newsletter consent in pretix.

Reason: A ticket purchase is not a consent to a newsletter.

Test: A test with orders with and without consent.
