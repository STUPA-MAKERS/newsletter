---
id: "000094"
title: The backend uses Python and FastAPI
kind: decision
status: approved
owner: frederikbeimgraben
updated: 2026-12-02
implementation: null
scope:
  - backend
---

# The backend uses Python and FastAPI

The backend must be written in Python with the framework FastAPI. The Python code must follow the code style of spezi-python and spezi-functional.

## Context

Each function of the user interface needs a REST endpoint (spec 000073), and an MCP server calls this API (spec 000074). New code of the owner follows the spezi kit, and the kit has code style rules only for Python.

## Decision

The backend is a Python project with FastAPI. The project adds spezi-python and spezi-functional as upstream specs. The frontend uses Angular, because the UI kit is an Angular library (spec 000085).

## Alternatives

| Alternative | Cause to not choose it |
| --- | --- |
| Python with Django. | Django adds a second way to build the API next to the REST endpoints. |
| TypeScript with NestJS. | The kit has no code style rules for TypeScript. |

## Consequences

The REST API gets its OpenAPI description from the types. The backend and the frontend use two languages.

Reason: The owner chose Python and FastAPI.

Test: Review.
