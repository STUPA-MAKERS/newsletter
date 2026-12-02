---
id: "000117"
title: An image of a submission is at most 10 MB
kind: functional
status: approved
owner: frederikbeimgraben
updated: 2026-12-02
implementation: null
scope:
  - backend
---

# An image of a submission is at most 10 MB

The submission form must reject an image that is larger than 10 MB.

Reason: Photos from phones are smaller than 10 MB, and the limit keeps the storage small.

Test: An API test with an image of 11 MB.
