---
id: "000155"
title: The pretix import takes the name and the language
kind: functional
status: approved
owner: frederikbeimgraben
updated: 2026-12-03
implementation: null
scope:
  - backend
---

# The pretix import takes the name and the language

The pretix import must store the attendee name as the name of the subscriber (spec 000137). It must store the language of the order as the language of the subscriber. When the tenant does not have that language, the import must use the default language.

Reason: pretix already holds the name and the language. The subscriber gets mails in the language of the order.

Test: A test with an order in a language of the tenant and an order in a different language.
