---
id: "000137"
title: A subscriber has a mail address, a name and a language
kind: functional
status: approved
owner: frederikbeimgraben
updated: 2026-12-02
implementation: null
scope:
  - backend
---

# A subscriber has a mail address, a name and a language

A subscriber must have a mail address, a name and a language. The name must be one optional text field. The language must be one of the languages of the tenant (spec 000071).

Reason: One name field is enough for a personal mail and agrees with the attendee name of pretix. The language selects the variant of a mail (spec 000072).

Test: A schema test: a subscriber without a name is valid, a subscriber with a language that the tenant does not have is not valid.
