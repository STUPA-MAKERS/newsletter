---
id: "000107"
title: Each automatic newsletter needs a release
kind: functional
status: approved
owner: frederikbeimgraben
updated: 2026-12-02
implementation: null
scope:
  - backend
---

# Each automatic newsletter needs a release

Each campaign of an automatic newsletter must get a release like each other campaign (spec 000033).

Reason: The content of a feed or a submission can be wrong. A second user checks each mail before the send.

Test: A test: the platform does not send a campaign of an automatic newsletter without a release.
