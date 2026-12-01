---
id: "000091"
title: An audit entry holds no data of a subscriber
kind: functional
status: approved
owner: frederikbeimgraben
updated: 2026-12-01
implementation: null
scope:
  - backend
---

# An audit entry holds no data of a subscriber

An audit entry must not contain personal data of a subscriber. It must refer to a subscriber only by the ID of the subscriber. A deletion of a subscriber must not change an audit entry.

Reason: A subscriber can delete its data (spec 000065), but a change of an old audit entry breaks the chain (spec 000077).

Test: A test: after the deletion of a subscriber, the chain check passes and no audit entry contains its data.
