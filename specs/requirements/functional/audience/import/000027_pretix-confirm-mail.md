---
id: "000027"
title: A pretix import always sends a confirm mail
kind: functional
status: draft
owner: LuigiCaracho
updated: 2026-12-01
implementation: null
scope:
  - backend
---

# A pretix import always sends a confirm mail

The pretix import must send a confirm mail to each imported subscriber. The subscription must become active only after the confirm link (spec 000023).

Reason: Only the confirm link proves that the address belongs to the person who gave the consent in pretix.

Test: A test: an imported subscriber gets no campaign mail before the confirm link.
