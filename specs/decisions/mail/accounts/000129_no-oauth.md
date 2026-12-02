---
id: "000129"
title: An SMTP or IMAP account logs in with a password
kind: decision
status: approved
owner: frederikbeimgraben
updated: 2026-12-02
implementation: null
scope:
  - backend
---

# An SMTP or IMAP account logs in with a password

An SMTP account and an IMAP account must log in with a user and a password. The platform must not support the OAuth login of Microsoft 365 or Google.

## Context

Microsoft 365 and Google prefer an OAuth login for SMTP and IMAP.

## Decision

The first version supports only the login with a user and a password.

## Alternatives

| Alternative | Cause to not choose it |
| --- | --- |
| OAuth for Microsoft 365 and Google. | It needs a registered app for each provider and a renewal of the tokens. |

## Consequences

A tenant with Microsoft 365 or Google needs an app password or a different mail account.

Reason: The owner put OAuth out of the scope of the first version.

Test: Review.
