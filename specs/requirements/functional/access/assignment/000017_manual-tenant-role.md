---
id: "000017"
title: The permission members.manage gives a tenant role by hand
kind: functional
status: draft
owner: LuigiCaracho
updated: 2026-12-01
implementation: null
scope:
  - backend
  - frontend
---

# The permission members.manage gives a tenant role by hand

A person with `members.manage` in a tenant must be able to give and remove a tenant role of that tenant by hand.

Reason: A tenant can add an editor without a change in the identity provider (spec 000002).

Test: An API test.
