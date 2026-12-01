---
id: "000074"
title: The MCP server has no rights of its own
kind: functional
status: draft
owner: LuigiCaracho
updated: 2026-12-01
implementation: null
scope:
  - backend
---

# The MCP server has no rights of its own

The MCP server must call the REST API with the token of a person. It must not have its own permissions.

Reason: An agent must not do more than its person.

Test: Review.
