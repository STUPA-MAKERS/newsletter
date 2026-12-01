---
id: "000006"
title: An unsubscribe applies to one tenant, a hard bounce to all tenants
kind: decision
status: draft
owner: LuigiCaracho
updated: 2026-12-01
implementation: null
scope:
  - backend
---

# An unsubscribe applies to one tenant, a hard bounce to all tenants

An unsubscribe must apply only to its tenant. A hard bounce and a complaint must apply to all tenants.

## Context

Subscribers are separate per tenant (spec 000008). A person can give consent to two tenants. A dead address or a complaint hurts the sender reputation of each tenant.

## Decision

The platform keeps unsubscribes per tenant. It keeps hard bounces and complaints in one global suppression list.

## Alternatives

| Alternative | Cause to not choose it |
| --- | --- |
| One global list for all unsubscribes. | An unsubscribe from one tenant would stop a consent to a different tenant. |
| No global list. | Each tenant would send to the same dead address again. |

## Consequences

A tenant does not need to know a dead address. The global list holds data of all tenants.

Reason: A consent is per tenant, but an address that does not work is dead for each tenant.

Test: Review.
