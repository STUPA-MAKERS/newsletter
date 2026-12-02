---
id: "000103"
title: An automation has a fixed set of steps
kind: functional
status: approved
owner: frederikbeimgraben
updated: 2026-12-02
implementation: null
scope:
  - backend
---

# An automation has a fixed set of steps

An automation must have a sequence of steps. Each step must be one of these: send a mail, wait for a time, set a tag, remove a tag, or branch by a tag.

Reason: A small set of steps is clear for users and easy to test.

Test: A test of each step kind.
