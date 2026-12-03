---
id: "000161"
title: An admin can undo the delete of a tenant
kind: functional
status: approved
owner: frederikbeimgraben
updated: 2026-12-03
implementation: null
scope:
  - backend
---

# An admin can undo the delete of a tenant

A user with `tenant.delete` must be able to undo the delete of a tenant in the 30 days (spec 000159). The undo must end the lock. A user of the tenant must not undo the delete.

Reason: The users of a locked tenant cannot log in. Only the admin who can delete can also undo.

Test: An API test of the undo with and without `tenant.delete`, before and after 30 days.
