---
id: "000007"
title: Only the permission tenant.create creates a tenant
kind: functional
status: draft
owner: LuigiCaracho
updated: 2026-12-01
implementation: null
scope:
  - backend
---

# Only the permission tenant.create creates a tenant

A person must have the global permission `tenant.create` to create a tenant.

Reason: A tenant sends mail with the name of an organization.

Test: An API test: a request without `tenant.create` gets status 403.
