---
id: "000223"
title: The platform stores only a hash of an agent token
kind: non-functional
status: draft
owner: frederikbeimgraben
updated: 2026-12-06
implementation: null
scope:
  - backend
---

# The platform stores only a hash of an agent token

The platform must store only a hash and a short prefix of each agent token (spec 000075). The user must see the full token only one time, when the user makes it.

Reason: A copy of the database must not give access to the API.

Test: A test that reads the database after a user makes a token.
