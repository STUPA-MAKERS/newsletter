---
id: "000136"
title: A system mail has no unsubscribe link
kind: functional
status: approved
owner: frederikbeimgraben
updated: 2026-12-02
implementation: null
scope:
  - backend
---

# A system mail has no unsubscribe link

A system mail must not contain an unsubscribe link (spec 000032). It must not have the headers `List-Unsubscribe` and `List-Unsubscribe-Post` (spec 000044).

Reason: A system mail answers an action of its receiver. Before the confirm link, no subscription exists to end.

Test: A test of the rendered body and headers of the system mails.
