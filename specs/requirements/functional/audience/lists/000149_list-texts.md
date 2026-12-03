---
id: "000149"
title: A list has a name and a description in each language
kind: functional
status: approved
owner: frederikbeimgraben
updated: 2026-12-03
implementation: null
scope:
  - backend
---

# A list has a name and a description in each language

A list must have a name and a description in each language of the tenant (spec 000071). When a language has no text, the platform must show the text of the default language.

Reason: The signup form and the preference page exist in each language (spec 000140).

Test: A test of the preference page in a language with a text and in a language without a text.
