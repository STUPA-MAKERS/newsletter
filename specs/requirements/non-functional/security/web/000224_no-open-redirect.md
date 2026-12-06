---
id: "000224"
title: The platform redirects only to known targets
kind: non-functional
status: draft
owner: frederikbeimgraben
updated: 2026-12-06
implementation: null
scope:
  - backend
---

# The platform redirects only to known targets

The platform must redirect only to a relative path of the platform or to the thank-you page of a list (spec 000225). The platform must ignore each other target.

Reason: An open redirect helps phishing in the name of a tenant.

Test: An API test with an external target.
