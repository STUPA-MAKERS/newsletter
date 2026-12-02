---
id: "000125"
title: A user imports subscribers from a CSV file
kind: functional
status: approved
owner: frederikbeimgraben
updated: 2026-12-02
implementation: null
scope:
  - backend
---

# A user imports subscribers from a CSV file

A user with `subscribers.import` must be able to import subscribers from a CSV file to a list. The import must send a confirm mail to each imported subscriber. The subscription must become active only after the confirm link (spec 000023).

Reason: A tenant moves its old distribution lists into the platform.

Test: A test: an imported subscriber gets no campaign mail before the confirm link.
