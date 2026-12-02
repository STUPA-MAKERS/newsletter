---
id: "000096"
title: Specs, backend, frontend and deploy share one repository
kind: decision
status: approved
owner: frederikbeimgraben
updated: 2026-12-02
implementation: null
scope:
  - backend
  - frontend
  - deploy
---

# Specs, backend, frontend and deploy share one repository

The specs, the backend, the frontend and the deployment must be in this one repository. The backend must be in `backend/`, the frontend in `frontend/` and the deployment in `deploy/`.

## Context

A change goes through one pull request that changes the spec and the code together (spec github.com/frederikbeimgraben/spezi:000003).

## Decision

`backend/` holds the Python project with `pyproject.toml`, `src/newsletter/` and `tests/`. `frontend/` holds the Angular project. `deploy/` holds the NixOS module and the build of the OCI image.

## Alternatives

| Alternative | Cause to not choose it |
| --- | --- |
| The Python project in the root of the repository. | The root then mixes the files of two projects. |
| One repository for the specs and one for each part. | A change of a spec and of its code needs two pull requests. |

## Consequences

The scope paths `backend`, `frontend` and `deploy` of the specs are real folders.

Reason: The owner chose one repository.

Test: Review.
