---
id: "000108"
title: A public list can have a public archive
kind: functional
status: approved
owner: frederikbeimgraben
updated: 2026-12-02
implementation: null
scope:
  - backend
  - frontend
---

# A public list can have a public archive

A user with `lists.write` must be able to switch on the archive of a public list. When the archive is on, the platform must show each sent campaign of the list on a public web page and in a public feed. The archive of a new list must be off.

Reason: A tenant shows its past newsletters, but it must decide to publish them.

Test: An API test with the archive on and off.
