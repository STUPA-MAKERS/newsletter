---
id: "000213"
title: A public health endpoint shows the state of the platform
kind: non-functional
status: approved
owner: frederikbeimgraben
updated: 2026-12-06
implementation: null
scope:
  - backend
---

# A public health endpoint shows the state of the platform

The platform must have a health endpoint without a login. It must show `ok` or an error for the app, the database and the background jobs. It must not show data of a tenant.

Reason: Load balancers and container hosts check the state without a login.

Test: An API test without a login and with a stopped database.
