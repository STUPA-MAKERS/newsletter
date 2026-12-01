---
id: "000076"
title: No agent token gets a human-only permission
kind: functional
status: draft
owner: LuigiCaracho
updated: 2026-12-01
implementation: null
scope:
  - backend
---

# No agent token gets a human-only permission

An agent token must not get `campaign.release`, `members.manage`, `roles.manage`, `mail.account` or `tenant.delete`.

Reason: A person must decide each send to all subscribers, each role and each credential.

Test: An API test.
