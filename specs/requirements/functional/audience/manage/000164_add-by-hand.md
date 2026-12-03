---
id: "000164"
title: A user adds a subscriber by hand
kind: functional
status: approved
owner: frederikbeimgraben
updated: 2026-12-03
implementation: null
scope:
  - backend
---

# A user adds a subscriber by hand

A user with `subscribers.import` must be able to add a subscriber to a list by hand. The platform must send a confirm mail to the new subscriber (spec 000023). The subscription must become active only after the confirm link.

Reason: Each way into a list needs the same proof of consent as the imports (spec 000027, 000125).

Test: An API test with and without `subscribers.import`: the subscription stays pending until the confirm link.
