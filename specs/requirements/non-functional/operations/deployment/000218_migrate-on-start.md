---
id: "000218"
title: The platform migrates the database at the start
kind: non-functional
status: approved
owner: frederikbeimgraben
updated: 2026-12-06
implementation: null
scope:
  - backend
---

# The platform migrates the database at the start

At the start, the platform must apply each open migration of the database. The platform must serve requests only after it applied all migrations.

Reason: One server per installation has no other instance that migrates at the same time (spec 000214).

Test: A test that starts the platform on a database of the previous version.
