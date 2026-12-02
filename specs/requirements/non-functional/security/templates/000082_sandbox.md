---
id: "000082"
title: The template renderer cannot read files or run code
kind: non-functional
status: draft
owner: LuigiCaracho
updated: 2026-12-01
implementation: null
scope:
  - backend
---

# The template renderer cannot read files or run code

The template renderer must not read files, open network connections or run code.

Reason: An editor must not attack the server through a template.

Test: A test with a malicious template.
