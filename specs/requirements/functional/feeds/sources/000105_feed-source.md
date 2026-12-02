---
id: "000105"
title: A feed is a content source
kind: functional
status: approved
owner: frederikbeimgraben
updated: 2026-12-02
implementation: null
scope:
  - backend
---

# A feed is a content source

A user with `campaign.write` must be able to add an RSS feed or a JSON feed as a content source of the tenant. A template and a campaign must be able to insert the entries of a feed.

Reason: Many tenants publish news on a website first.

Test: A unit test of the renderer with a sample RSS feed and a sample JSON feed.
