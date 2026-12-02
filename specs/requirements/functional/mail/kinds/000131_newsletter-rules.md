---
id: "000131"
title: Automation mails and welcome mails follow the rules of campaign mails
kind: functional
status: approved
owner: frederikbeimgraben
updated: 2026-12-02
implementation: null
scope:
  - backend
---

# Automation mails and welcome mails follow the rules of campaign mails

Each rule for a campaign mail must also apply to each newsletter mail (spec 000031, 000032, 000044, 000046, 000048, 000088, 000110, 000127). A newsletter mail is a campaign mail, a mail of an automation (spec 000103) or the welcome mail of a list (spec 000058).

Reason: These mails go to subscribers and advertise like a campaign. The same rules prevent gaps in the law and a second send path.

Test: A test of the rendered mail and of the send queue for an automation mail and for a welcome mail.
