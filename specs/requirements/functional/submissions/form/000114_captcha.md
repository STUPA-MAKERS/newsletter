---
id: "000114"
title: The submission form uses a self-hosted captcha
kind: functional
status: approved
owner: frederikbeimgraben
updated: 2026-12-02
implementation: null
scope:
  - backend
  - frontend
---

# The submission form uses a self-hosted captcha

The submission form must check an ALTCHA proof of work before it accepts a submission. The captcha must not send data to a third party.

Reason: A bot must not fill the form. The platform must not share the data of the submitter.

Test: An API test without a valid proof of work.
