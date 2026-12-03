---
id: "000138"
title: A tenant defines its own subscriber fields
kind: functional
status: approved
owner: frederikbeimgraben
updated: 2026-12-02
implementation: null
scope:
  - backend
---

# A tenant defines its own subscriber fields

A user with `tenant.settings` must be able to make, edit and delete the subscriber fields of the tenant. Each field must be a text field with one line or a select field with fixed values. Each field must belong to one tenant.

Reason: A tenant needs data such as the course of study. A field decides which personal data the tenant collects, like the consent texts.

Test: An API test for each field type and a test without `tenant.settings`.
