---
id: "000135"
title: A system mail has no tracking
kind: functional
status: approved
owner: frederikbeimgraben
updated: 2026-12-02
implementation: null
scope:
  - backend
---

# A system mail has no tracking

A system mail must not contain an image or a redirect link that counts opens or clicks (spec 000110). Each link must go directly to its target.

Reason: A system mail has no statistics. Before the confirm link, no consent to the count exists.

Test: A test of the rendered system mails.
