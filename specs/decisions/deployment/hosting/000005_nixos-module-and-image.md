---
id: "000005"
title: The platform ships as a NixOS module and as an OCI image
kind: decision
status: draft
owner: LuigiCaracho
updated: 2026-12-01
implementation: null
scope:
  - deploy
---

# The platform ships as a NixOS module and as an OCI image

The platform must ship as a NixOS module and as an OCI image.

## Context

STUPA-MAKERS runs its services on NixOS hosts. Other organizations can use a container host.

## Decision

The repository provides a NixOS module and an OCI image of the same version.

## Alternatives

| Alternative | Cause to not choose it |
| --- | --- |
| Only a NixOS module. | Other organizations cannot use it without NixOS. |
| Only an OCI image. | The NixOS hosts of STUPA-MAKERS need a module. |

## Consequences

Two artifacts need a test for each release.

Reason: The owner wants both forms.

Test: Review.
