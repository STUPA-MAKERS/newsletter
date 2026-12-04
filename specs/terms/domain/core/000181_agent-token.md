---
id: "000181"
title: Agent token
kind: term
status: approved
owner: frederikbeimgraben
updated: 2026-12-04
implementation: null
scope:
  - specs/
---

# Agent token

In this project, the term must mean a token of a user for the API, with a scope and an end time (spec 000075).

## Synonyms

- `API key`
- `access token`

## Example

The agent token of the user has only `campaign.read`.

Reason: Agents work through the API with less rights than their user (spec 000076).

Test: Review.
