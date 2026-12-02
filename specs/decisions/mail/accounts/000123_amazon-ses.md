---
id: "000123"
title: A tenant can send through Amazon SES
kind: decision
status: approved
owner: frederikbeimgraben
updated: 2026-12-02
implementation: null
scope:
  - backend
---

# A tenant can send through Amazon SES

A tenant must be able to send through Amazon SES in place of its SMTP account.

## Context

Some tenants send many mails. Their own SMTP server limits the send rate (spec 000048).

## Decision

The platform supports one mail API: Amazon SES. The platform gets the bounces and the complaints of SES from an SNS webhook.

## Alternatives

| Alternative | Cause to not choose it |
| --- | --- |
| Only SMTP. | A tenant with many subscribers needs a high send rate. |
| Postmark. | The owner chose SES. SES has a region in the EU. |
| Brevo. | The owner chose SES. |

## Consequences

The platform has two send paths: SMTP and SES. Each path needs its own test of the bounces.

Reason: The owner chose SES as the one mail API of the first version.

Test: Review.
