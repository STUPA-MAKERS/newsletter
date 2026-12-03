---
id: "000154"
title: The pretix import runs every 15 minutes
kind: functional
status: approved
owner: frederikbeimgraben
updated: 2026-12-03
implementation: null
scope:
  - backend
---

# The pretix import runs every 15 minutes

The platform must import the new orders of each switched-on pretix event every 15 minutes (spec 000153). The import must take only orders with consent, tag each subscriber with its event and send a confirm mail (spec 000025, 000026, 000027).

Reason: The confirm mail must come soon after the purchase, while the attendee still knows the event.

Test: A test with a clock: an order with consent gets a confirm mail at the next run, at most 15 minutes later.
