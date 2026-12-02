---
id: "000124"
title: The platform gets the bounces of SES from a webhook
kind: functional
status: approved
owner: frederikbeimgraben
updated: 2026-12-02
implementation: null
scope:
  - backend
---

# The platform gets the bounces of SES from a webhook

The platform must take the bounces and the complaints of Amazon SES from an SNS webhook.

Reason: A tenant with SES gets no bounce in its IMAP mailbox.

Test: A test with a sample SNS message.
