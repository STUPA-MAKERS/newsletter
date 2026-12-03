---
id: "000143"
title: A user deletes only a field that nothing uses
kind: functional
status: approved
owner: frederikbeimgraben
updated: 2026-12-02
implementation: null
scope:
  - backend
---

# A user deletes only a field that nothing uses

The platform must reject the deletion of a field when a segment, a template or a signup form uses the field. A deletion must remove each value of the field.

Reason: A segment or a template without its field changes a campaign without a message. Data without a purpose must not stay.

Test: An API test: the deletion of a used field gets status 409. After the deletion of an unused field, no value of it exists.
