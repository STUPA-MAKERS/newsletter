---
id: "000106"
title: The platform makes a newsletter from feeds at a fixed time
kind: functional
status: approved
owner: frederikbeimgraben
updated: 2026-12-02
implementation: null
scope:
  - backend
---

# The platform makes a newsletter from feeds at a fixed time

A user with `campaign.write` must be able to set up an automatic newsletter with sources, lists, a template, a weekday and a time. A source must be a feed or the accepted submissions of the tenant. At each weekday and time, the platform must make a campaign in the state `draft` with all new entries since the last campaign. The platform must not make a campaign when there is no new entry.

Reason: A tenant sends its news each week without manual work.

Test: A test with a feed with new entries and a test with a feed without new entries.
