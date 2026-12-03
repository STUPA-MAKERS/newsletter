---
id: "000170"
title: The platform account sends the notification mails
kind: functional
status: approved
owner: frederikbeimgraben
updated: 2026-12-03
implementation: null
scope:
  - backend
---

# The platform account sends the notification mails

The platform must send each notification mail through the SMTP account in the configuration of the deployment. The mail must go to the address from the OIDC login of the user. A notification mail must not count toward the send rate of a tenant (spec 000048).

Reason: A notification about a failed mail account of a tenant must still arrive.

Test: A test: a notification mail uses the account of the deployment while the mail account of the tenant fails.
