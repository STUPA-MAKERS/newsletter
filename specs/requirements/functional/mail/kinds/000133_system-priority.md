---
id: "000133"
title: A system mail goes before each newsletter mail
kind: functional
status: approved
owner: frederikbeimgraben
updated: 2026-12-02
implementation: null
scope:
  - backend
---

# A system mail goes before each newsletter mail

Each system mail must count for the send rate of the tenant (spec 000048). The send queue must send each system mail in the queue before the newsletter mails in the queue.

Reason: The send rate protects the mail server. A new subscriber must not wait hours for the confirm link during a large campaign.

Test: A test of the send queue: a confirm mail during a campaign send goes out first, and the hourly limit holds.
