---
id: "000004"
title: Each tenant sends and receives through its own mail account
kind: decision
status: draft
owner: LuigiCaracho
updated: 2026-12-02
implementation: null
scope:
  - backend
---

# Each tenant sends and receives through its own mail account

Each tenant must send through its own SMTP account or its own Amazon SES account (spec 000123). Each tenant must receive through its own IMAP account.

## Context

Each tenant sends with its own sender address and domain. Replies and bounces arrive in the mailbox of the tenant.

## Decision

The tenant owner stores one SMTP account and one IMAP account in the platform.

## Alternatives

| Alternative | Cause to not choose it |
| --- | --- |
| One central relay for all tenants. | The tenants have different domains and senders. |
| Only a mail API provider such as Postmark or SES. | The owner chose SMTP and IMAP. A tenant can use SES in addition (spec 000123). |

## Consequences

Each tenant controls its sender domain. The send rate depends on the mail server of the tenant.

Reason: The owner wants each tenant to bring its own mail access.

Test: Review.
