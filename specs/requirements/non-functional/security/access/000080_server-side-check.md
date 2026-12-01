---
id: "000080"
title: The server checks each permission
kind: non-functional
status: draft
owner: LuigiCaracho
updated: 2026-12-01
implementation: null
scope:
  - backend
---

# The server checks each permission

The server must check each permission. The user interface must not be the only check.

Reason: A person can call the API without the user interface.

Test: An API test for each endpoint.
