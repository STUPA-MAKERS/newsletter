---
id: "000150"
title: A user writes the welcome mail in the block editor
kind: functional
status: approved
owner: frederikbeimgraben
updated: 2026-12-03
implementation: null
scope:
  - backend
---

# A user writes the welcome mail in the block editor

A user with `lists.write` must write the welcome mail of a list in the block editor (spec 000126). The welcome mail must use one template of the tenant and have one variant for each language. The welcome mail must not need a release.

Reason: A user writes each newsletter mail with the same tool. An automation also needs no release (spec 000104).

Test: An API test: a user with `lists.write` saves a welcome mail, and a confirmed subscriber gets it without a release.
