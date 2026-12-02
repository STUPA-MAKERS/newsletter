---
id: "000001"
title: The newsletter platform is a standalone application
kind: decision
status: draft
owner: LuigiCaracho
updated: 2026-12-01
implementation: null
scope:
  - backend
  - frontend
  - deploy
---

# The newsletter platform is a standalone application

The newsletter platform must be a standalone application with its own repository, database and deployment.

## Context

STUPA-Workflow already has RBAC, an audit chain, an MCP server and a ticket inbox. Some tenants of the newsletter platform do not use STUPA-Workflow.

## Decision

The platform is a separate application. It copies the rules of STUPA-Workflow where they apply. It does not call STUPA-Workflow at run time.

## Alternatives

| Alternative | Cause to not choose it |
| --- | --- |
| A module inside STUPA-Workflow. | A tenant must not need STUPA-Workflow to send a newsletter. |
| A standalone application that sends replies to the tickets of STUPA-Workflow. | The tenant would need STUPA-Workflow for replies. |

## Consequences

The platform can run alone. The team must maintain a second code base with similar parts.

Reason: The owner wants a platform that is independent of STUPA-Workflow.

Test: Review.
