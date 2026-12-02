---
id: "000022"
title: A segment selects subscribers by tags and select fields
kind: functional
status: draft
owner: LuigiCaracho
updated: 2026-12-02
implementation: null
scope:
  - backend
  - frontend
---

# A segment selects subscribers by tags and select fields

A segment must be a filter of tags and of the values of select fields (spec 000138). It must not filter by a text field. It must not belong to a list. A campaign with a segment must go only to the subscribers of its lists that match the filter.

Reason: A tenant sends to the subscribers of one event or one interest.

Test: A unit test of the filter with a tag, a select value and a campaign to two lists.
