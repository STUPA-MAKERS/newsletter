---
id: "000116"
title: The tenant sets the number of images of a submission
kind: functional
status: approved
owner: frederikbeimgraben
updated: 2026-12-02
implementation: null
scope:
  - backend
---

# The tenant sets the number of images of a submission

A user with `tenant.settings` must be able to set the maximum number of images of a submission, from 0 to 10. The submission form must reject more images than this number.

Reason: Each tenant needs a different number of images, but the platform must limit the storage.

Test: An API test above the number.
