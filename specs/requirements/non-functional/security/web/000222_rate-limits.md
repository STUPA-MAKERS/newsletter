---
id: "000222"
title: Public forms and the API have rate limits
kind: non-functional
status: approved
owner: frederikbeimgraben
updated: 2026-12-06
implementation: null
scope:
  - backend
---

# Public forms and the API have rate limits

The platform must limit the requests per IP address to the signup forms, the submission forms, the preference links and the unsubscribe links. It must limit the requests per agent token to the API. The operator sets each limit through environment variables.

Reason: Forms without a login attract spam and mail bombs. An agent can overload the API in a loop.

Test: An API test that sends more requests than the limit.
