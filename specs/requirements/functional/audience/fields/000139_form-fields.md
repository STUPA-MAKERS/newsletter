---
id: "000139"
title: Each public list chooses the fields of its signup form
kind: functional
status: approved
owner: frederikbeimgraben
updated: 2026-12-02
implementation: null
scope:
  - backend
---

# Each public list chooses the fields of its signup form

A user with `lists.write` must be able to choose the fields that the signup form of a public list shows. For each chosen field, the user must decide if the signup needs a value. The signup form must reject a signup without a value for a required field.

Reason: A list for an event needs different data than a general newsletter. Each form asks only for the data that it needs.

Test: An API test: a signup without a required field gets status 422, a signup without an optional field passes.
