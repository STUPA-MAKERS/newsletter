---
id: "000168"
title: A user gets notifications in the app and by mail
kind: functional
status: approved
owner: frederikbeimgraben
updated: 2026-12-03
implementation: null
scope:
  - backend
---

# A user gets notifications in the app and by mail

The platform must show each notification of a user in the app. The platform must also send each notification by mail. A user must be able to switch off the mail for each kind of notification (spec 000169).

Reason: Users open the platform rarely. Without a mail, a release can wait for days.

Test: An API test: a new user gets a mail for each kind, and gets no mail for a kind after the switch-off.
