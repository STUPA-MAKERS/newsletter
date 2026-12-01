---
id: "000003"
title: Replies go to an inbox of the platform
kind: decision
status: draft
owner: LuigiCaracho
updated: 2026-12-01
implementation: null
scope:
  - backend
  - frontend
---

# Replies go to an inbox of the platform

A reply to a newsletter must become a ticket in the inbox of the platform.

## Context

Subscribers reply to newsletters. A tenant must answer them and tag the subscriber. STUPA-Workflow has a ticket inbox, but the platform is standalone (spec 000001).

## Decision

The platform reads the IMAP mailbox of the tenant and makes a ticket for each reply.

## Alternatives

| Alternative | Cause to not choose it |
| --- | --- |
| Send replies to the tickets of STUPA-Workflow. | The platform is standalone (spec 000001). |
| Leave replies in the mailbox of the tenant. | The platform cannot tag the subscriber from the reply. |

## Consequences

The platform links a reply to its subscriber and campaign. The team must maintain a second ticket inbox.

Reason: The owner wants the replies in the platform.

Test: Review.
