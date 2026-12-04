---
id: "000178"
title: Permission
kind: term
status: approved
owner: frederikbeimgraben
updated: 2026-12-04
implementation: null
scope:
  - specs/
---

# Permission

In this project, the term must mean the right to do one function, for example `campaign.release`. Only the keys of the catalog exist (spec 000092).

## Synonyms

- `privilege`

## Example

A user without the permission `lists.write` cannot delete a list.

Reason: Each check in the code refers to one key of the catalog.

Test: Review.
