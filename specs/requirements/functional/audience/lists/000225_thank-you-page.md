---
id: "000225"
title: A public list can have a thank-you page on the website of the tenant
kind: functional
status: draft
owner: frederikbeimgraben
updated: 2026-12-06
implementation: null
scope:
  - backend
  - frontend
---

# A public list can have a thank-you page on the website of the tenant

A user with `lists.write` can enter the address of a thank-you page for a public list. After a signup through the signup form of this list, the platform must redirect to this page. Without an address, the platform must show its own page.

Reason: Clubs embed the signup form on their website and want the subscriber to stay there.

Test: An end-to-end test with and without an address.
