---
id: "000160"
title: A locked tenant keeps only the unsubscribe pages
kind: functional
status: approved
owner: frederikbeimgraben
updated: 2026-12-03
implementation: null
scope:
  - backend
---

# A locked tenant keeps only the unsubscribe pages

While the lock of a tenant lasts, the unsubscribe links and the preference pages of the tenant must work (spec 000159). Its signup forms, its archives and its submission forms must not work.

Reason: A subscriber must always be able to unsubscribe. A new signup to a tenant that goes away has no use.

Test: An HTTP test of each public page of a locked tenant.
