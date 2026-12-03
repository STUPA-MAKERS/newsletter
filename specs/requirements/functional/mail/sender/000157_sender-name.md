---
id: "000157"
title: A list can set its own sender name
kind: functional
status: approved
owner: frederikbeimgraben
updated: 2026-12-03
implementation: null
scope:
  - backend
---

# A list can set its own sender name

A user with `mail.account` must be able to set the default sender name of the tenant. A user with `lists.write` must be able to set a sender name for a list. A mail to a list must use the sender name of the list, else the default sender name. The sender name must be the same in all languages.

The sender address must always be the address of the mail account of the tenant (spec 000040).

Reason: A tenant with many lists can show a clear sender for each list. One address keeps SPF and DMARC simple.

Test: A test of the rendered mail with and without a sender name of the list.
