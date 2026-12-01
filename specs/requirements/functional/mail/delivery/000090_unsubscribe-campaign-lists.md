---
id: "000090"
title: An unsubscribe ends the lists of its campaign
kind: functional
status: approved
owner: frederikbeimgraben
updated: 2026-12-01
implementation: null
scope:
  - backend
---

# An unsubscribe ends the lists of its campaign

An unsubscribe from a campaign mail must end the subscriptions of the subscriber to the lists of that campaign. It must not end a subscription to a different list. This applies to the link in the mail (spec 000032) and to the one-click unsubscribe (spec 000044).

Reason: A subscriber who does not want one list must keep the other lists. The preference page can end each list (spec 000059).

Test: A test: a subscriber of three lists unsubscribes from a campaign to two of them and keeps the third.
