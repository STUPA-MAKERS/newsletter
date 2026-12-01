---
id: "000022"
title: A segment selects subscribers by tags
kind: functional
status: draft
owner: LuigiCaracho
updated: 2026-12-01
implementation: null
scope:
  - backend
  - frontend
---

# A segment selects subscribers by tags

A segment must be a filter of tags. It must not belong to a list. A campaign with a segment must go only to the subscribers of its lists that match the filter.

Reason: A tenant sends to the subscribers of one event or one interest.

Test: A unit test of the filter with a campaign to two lists.
