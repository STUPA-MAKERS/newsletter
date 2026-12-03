---
id: "000140"
title: The signup form sets the language of the subscriber
kind: functional
status: approved
owner: frederikbeimgraben
updated: 2026-12-02
implementation: null
scope:
  - backend
---

# The signup form sets the language of the subscriber

The signup form must be available in each language of the tenant (spec 000071). The platform must store the language of the form page as the language of the new subscriber. The first page must use the language of the browser when the tenant has it, else the default language.

Reason: A person who fills in the form in English wants the mails in English. The form needs no extra field for the language.

Test: An end-to-end test with a browser in English and a browser in a language that the tenant does not have.
