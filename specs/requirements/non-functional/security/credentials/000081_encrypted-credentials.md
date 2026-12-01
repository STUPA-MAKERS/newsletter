---
id: "000081"
title: Mail passwords are encrypted in the database
kind: non-functional
status: draft
owner: LuigiCaracho
updated: 2026-12-01
implementation: null
scope:
  - backend
---

# Mail passwords are encrypted in the database

The platform must store each mail password encrypted. The key must not be in the database.

Reason: A copy of the database must not give the mail accounts.

Test: Review.
