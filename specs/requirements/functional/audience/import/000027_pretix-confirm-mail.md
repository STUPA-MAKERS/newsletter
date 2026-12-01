---
id: "000027"
title: A pretix import without a full proof sends a confirm mail
kind: functional
status: draft
owner: LuigiCaracho
updated: 2026-12-01
implementation: null
scope:
  - backend
---

# A pretix import without a full proof sends a confirm mail

The import must send a confirm mail when the pretix order has no consent text, no time or no name of the tenant. Otherwise, it must not send one.

Reason: A second confirm mail loses many subscribers, but a consent without proof is not valid.

Test: A test with a full and with a partial proof.
