---
id: "000095"
title: The platform stores its data in PostgreSQL
kind: decision
status: approved
owner: frederikbeimgraben
updated: 2026-12-02
implementation: null
scope:
  - backend
  - deploy
---

# The platform stores its data in PostgreSQL

The platform must store its data in PostgreSQL.

## Context

The send queue, the IMAP reader and the user interface write at the same time. The send queue must send a campaign at most one time to each subscriber, also after a restart (spec 000039).

## Decision

The backend uses one PostgreSQL database. The NixOS module and the OCI image of the platform (spec 000005) work with this database.

## Alternatives

| Alternative | Cause to not choose it |
| --- | --- |
| SQLite. | Only one writer at a time can change the database. |

## Consequences

Each deployment needs a PostgreSQL service.

Reason: The owner chose PostgreSQL.

Test: Review.
