---
id: "000219"
title: A server session holds the login of a user
kind: non-functional
status: approved
owner: frederikbeimgraben
updated: 2026-12-06
implementation: null
scope:
  - backend
  - frontend
---

# A server session holds the login of a user

After the OIDC login, the platform must keep the session of the user in the database. The browser must get only a cookie with a random session ID. The cookie must have the flags `HttpOnly`, `Secure` and `SameSite=Lax`.

Reason: The platform can end a session at once, for example at the lock of a tenant (spec 000159).

Test: A test of the cookie flags after the login.
