---
id: "000167"
title: A user exports the subscribers of a list
kind: functional
status: approved
owner: frederikbeimgraben
updated: 2026-12-03
implementation: null
scope:
  - backend
---

# A user exports the subscribers of a list

A user with `subscribers.export` must be able to export the subscribers of a list as a CSV file. The file must contain the mail address, the name, the language, the tenant fields, the tags, the status and the date of the consent. The file must not contain open or click data.

The audit must record the user, the time and the list of each export.

Reason: A tenant must be able to take its data with it. An export takes all addresses out of the platform, so it has its own permission.

Test: An API test with and without `subscribers.export`, a check of the columns and a check of the audit entry.
