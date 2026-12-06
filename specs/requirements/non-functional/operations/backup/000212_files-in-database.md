---
id: "000212"
title: Uploaded files are in the database
kind: non-functional
status: approved
owner: frederikbeimgraben
updated: 2026-12-06
implementation: null
scope:
  - backend
---

# Uploaded files are in the database

The platform must store each uploaded file in the PostgreSQL database, for example an image of a submission (spec 000115). The platform must not store data in a folder of the host.

Reason: One backup of the database holds all data (spec 000211).

Test: Review.
