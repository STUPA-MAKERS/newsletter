---
id: "000174"
title: A failed mail account pauses the campaigns
kind: functional
status: approved
owner: frederikbeimgraben
updated: 2026-12-03
implementation: null
scope:
  - backend
---

# A failed mail account pauses the campaigns

When the login or the connection to the SMTP account of a tenant fails, the send queue must try again for 15 minutes. After 15 minutes without success, each campaign of the tenant in the send must go to `paused` (spec 000093). The platform must then notify the users (spec 000169).

System mails and automation mails must wait in the send queue. They must follow the retry rule of temporary errors (spec 000172).

Reason: A short outage recovers without help. A wrong password needs a person. A campaign must not go out days late without a decision.

Test: A test with a clock and a test SMTP server that refuses the login. After 15 minutes, the campaign has the state `paused`. The users get a notification.
