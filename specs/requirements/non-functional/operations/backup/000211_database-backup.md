---
id: "000211"
title: A backup of the database restores the whole platform
kind: non-functional
status: approved
owner: frederikbeimgraben
updated: 2026-12-06
implementation: null
scope:
  - backend
---

# A backup of the database restores the whole platform

A backup of the PostgreSQL database must be enough to restore all data of the platform. The operator makes the backups outside of the platform.

Reason: The NixOS hosts and the container hosts have their own backup tools.

Test: Review: a restore of a database dump into an empty database gives a platform that works with all data.
