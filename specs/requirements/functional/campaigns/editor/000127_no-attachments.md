---
id: "000127"
title: A campaign mail has no attachment
kind: functional
status: approved
owner: frederikbeimgraben
updated: 2026-12-02
implementation: null
scope:
  - backend
---

# A campaign mail has no attachment

A campaign mail must not have a file attachment. A user must use a link to a file.

Reason: An attachment makes each mail large and increases the spam score.

Test: A test of the rendered MIME parts.
