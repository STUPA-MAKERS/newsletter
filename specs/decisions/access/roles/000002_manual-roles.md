---
id: "000002"
title: Roles come from OIDC groups and from a manual assignment
kind: decision
status: draft
owner: LuigiCaracho
updated: 2026-12-01
implementation: null
scope:
  - backend
---

# Roles come from OIDC groups and from a manual assignment

A role assignment must come from an OIDC group mapping or from a manual assignment in the platform.

## Context

STUPA-Workflow permits roles only from OIDC groups ([roles-from-oidc](https://github.com/STUPA-MAKERS/STUPA-Workflow/blob/main/specs/requirements/functional/administration/accounts/000154_roles-from-oidc.md)). Not every tenant can get a group in the identity provider.

## Decision

Each user logs in through OIDC (spec 000010). A group mapping gives roles. A person with the permission `members.manage` can also give a tenant role by hand.

## Alternatives

| Alternative | Cause to not choose it |
| --- | --- |
| Roles only from OIDC groups, as in STUPA-Workflow. | A tenant without control of the identity provider cannot add an editor. |
| Local accounts with local roles. | Each user already has an OIDC account. |

## Consequences

A tenant can add an editor without a change in the identity provider. The audit must show the source of each assignment.

Reason: The owner wants manual roles in addition to OIDC groups.

Test: Review.
