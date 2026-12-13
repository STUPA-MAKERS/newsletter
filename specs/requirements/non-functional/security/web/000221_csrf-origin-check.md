---
id: "000221"
title: A request that changes data must come from the platform
kind: non-functional
status: approved
owner: frederikbeimgraben
updated: 2026-12-06
implementation: null
scope:
  - backend
---

# A request that changes data must come from the platform

This rule applies to each request with a session cookie and a method other than `GET`, `HEAD` or `OPTIONS`. The platform must refuse such a request when its `Origin` header does not agree with the base URL.

Reason: Together with `SameSite=Lax` (spec 000219), this check stops cross-site request forgery.

Test: An API test with a wrong `Origin` header.
