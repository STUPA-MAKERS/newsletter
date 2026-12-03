---
id: "000076"
title: The configuration limits the permissions of agent tokens
kind: functional
status: draft
owner: LuigiCaracho
updated: 2026-12-03
implementation: null
scope:
  - backend
---

# The configuration limits the permissions of agent tokens

An agent token must get only a permission that the configuration of the deployment allows. A user with `tenant.settings` must be able to remove permissions from this list for the tenant. When the configuration has no list, an agent token must not get `campaign.release`, `members.manage`, `roles.manage`, `mail.account`, `pretix.connect`, `subscribers.delete`, `subscribers.export`, `tenant.delete`, `automations.write`, `inbox.reply` or `submissions.review`.

Reason: The operator decides which functions an agent can do. A careful tenant can allow less.

Test: An API test with the default list, with a list in the configuration and with a smaller list of the tenant.
