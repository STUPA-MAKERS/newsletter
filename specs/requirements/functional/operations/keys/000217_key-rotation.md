---
id: "000217"
title: A command changes the key for the credentials
kind: functional
status: approved
owner: frederikbeimgraben
updated: 2026-12-06
implementation: null
scope:
  - backend
---

# A command changes the key for the credentials

A command line command must encrypt all stored credentials again with a new key. It must read the old key and the new key from two environment variables. A credential must stay usable after the command.

Reason: The operator must change a lost key without new input from each tenant.

Test: A test that changes the key and then reads each credential.
