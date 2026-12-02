---
id: "000041"
title: A mail host must be on the allowlist
kind: functional
status: draft
owner: LuigiCaracho
updated: 2026-12-01
implementation: null
scope:
  - backend
  - deploy
---

# A mail host must be on the allowlist

The platform must connect only to a mail host on the allowlist of the deployment.

Reason: A free host lets a tenant scan the internal network of the server.

Test: A test: a host that is not on the list gets an error.
