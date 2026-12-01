---
id: "000078"
title: Read, check and revert of the audit are separate permissions
kind: functional
status: draft
owner: LuigiCaracho
updated: 2026-12-01
implementation: null
scope:
  - backend
---

# Read, check and revert of the audit are separate permissions

The audit must use the separate permissions `audit.read`, `audit.verify` and `audit.revert`.

Reason: A person who reads the audit must not undo changes.

Test: An API test.
