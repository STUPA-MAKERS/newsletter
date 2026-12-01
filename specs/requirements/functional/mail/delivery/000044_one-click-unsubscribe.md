---
id: "000044"
title: Each mail has a one-click unsubscribe
kind: functional
status: draft
owner: LuigiCaracho
updated: 2026-12-01
implementation: null
scope:
  - backend
---

# Each mail has a one-click unsubscribe

Each campaign mail must have the headers `List-Unsubscribe` and `List-Unsubscribe-Post` of RFC 8058.

Reason: Large mail providers reject bulk mail without them.

Test: A test of the rendered headers.
