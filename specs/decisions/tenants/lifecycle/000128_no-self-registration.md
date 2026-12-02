---
id: "000128"
title: An organization does not create its own tenant
kind: decision
status: approved
owner: frederikbeimgraben
updated: 2026-12-02
implementation: null
scope:
  - backend
---

# An organization does not create its own tenant

An organization must not create its own tenant. Only a user with `tenant.create` must create a tenant (spec 000007).

## Context

The tenants of the first version come from the OIDC environment of the operator.

## Decision

The first version has no self-registration of tenants.

## Alternatives

| Alternative | Cause to not choose it |
| --- | --- |
| A request form with an approval by a user with `tenant.create`. | It needs contracts, abuse protection and billing. |

## Consequences

The operator makes each tenant by hand.

Reason: The owner put the self-registration out of the scope of the first version.

Test: Review.
