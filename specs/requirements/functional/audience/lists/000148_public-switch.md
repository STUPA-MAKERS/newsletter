---
id: "000148"
title: A list switches between public and non-public
kind: functional
status: approved
owner: frederikbeimgraben
updated: 2026-12-03
implementation: null
scope:
  - backend
---

# A list switches between public and non-public

A user with `lists.write` must be able to make a public list non-public and a non-public list public. A non-public list must have no signup form, no embed code, no QR code and no archive (spec 000061, 000062, 000108). The change must not end a subscription.

Reason: A tenant closes the signup of an event list after the event. A consent applies to the list, not to its form.

Test: An API test: after the change to non-public, the signup URL gets status 404 and each subscription stays active.
