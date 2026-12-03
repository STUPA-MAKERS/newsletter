---
id: "000151"
title: A tenant stores one pretix connection
kind: functional
status: approved
owner: frederikbeimgraben
updated: 2026-12-03
implementation: null
scope:
  - backend
---

# A tenant stores one pretix connection

A user with `pretix.connect` must be able to store one pretix connection of the tenant: the URL, the organizer and an API token. The platform must read the events and the orders of the organizer only through the REST API of pretix.

Reason: Templates insert the next events (spec 000030). Automations start relative to the date of an event (spec 000102). The import reads the orders (spec 000025).

Test: An API test with and without `pretix.connect`, against a test pretix API.
