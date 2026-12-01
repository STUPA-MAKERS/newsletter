---
id: "000033"
title: A second user releases a campaign
kind: functional
status: draft
owner: LuigiCaracho
updated: 2026-12-01
implementation: null
scope:
  - backend
  - frontend
---

# A second user releases a campaign

A user with `campaign.release` must release a campaign before the send. The author must not release it.

Reason: A second user finds errors before all subscribers get the mail.

Test: An API test: the author gets status 403 for the release.
