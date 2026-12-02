---
id: "000018"
title: The OIDC sync does not remove a manual assignment
kind: functional
status: draft
owner: LuigiCaracho
updated: 2026-12-01
implementation: null
scope:
  - backend
---

# The OIDC sync does not remove a manual assignment

The OIDC sync must not remove a manual role assignment.

Reason: A manual assignment has no OIDC group that can keep it.

Test: A test: after a sync without the group, the manual assignment stays.
