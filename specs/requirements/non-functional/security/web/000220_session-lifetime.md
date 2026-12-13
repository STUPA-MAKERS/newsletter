---
id: "000220"
title: A session ends after a time without use and after a maximum time
kind: non-functional
status: approved
owner: frederikbeimgraben
updated: 2026-12-06
implementation: null
scope:
  - backend
---

# A session ends after a time without use and after a maximum time

A session of a user must end after a time without a request and after a maximum time from the login. The operator sets both times through environment variables. The default values are 8 hours and 7 days.

Reason: A forgotten browser must not keep access for a long time.

Test: A test with short times and a clock that moves forward.
