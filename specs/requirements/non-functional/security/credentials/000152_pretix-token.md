---
id: "000152"
title: The pretix connection is protected like a mail account
kind: non-functional
status: approved
owner: frederikbeimgraben
updated: 2026-12-03
implementation: null
scope:
  - backend
---

# The pretix connection is protected like a mail account

The platform must connect only to a pretix host on the allowlist of the deployment (spec 000041). The platform must store the API token encrypted, with the key outside the database (spec 000081).

Reason: A free host lets a tenant scan the internal network of the server. A copy of the database must not give access to pretix.

Test: A test: a host that is not on the list gets an error. Review: the database has no API token in plain text.
