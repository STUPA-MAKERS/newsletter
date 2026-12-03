---
id: "000163"
title: The final delete removes the audit of the tenant
kind: functional
status: approved
owner: frederikbeimgraben
updated: 2026-12-03
implementation: null
scope:
  - backend
---

# The final delete removes the audit of the tenant

The final delete of a tenant must delete the audit of the tenant (spec 000159). The audit of the platform must keep the user, the time and the tenant of each delete and of each undo.

Reason: Without the tenant, a revert from its audit is not possible. The entry in the audit of the platform shows who deleted the tenant.

Test: A test: after the final delete, the tenant audit is gone and the platform audit has the entry.
