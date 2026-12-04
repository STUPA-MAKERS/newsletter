---
id: "000173"
title: Three soft bounces block the address in the tenant
kind: functional
status: approved
owner: frederikbeimgraben
updated: 2026-12-03
implementation: null
scope:
  - backend
---

# Three soft bounces block the address in the tenant

After three soft bounces in a row from three different mails, the platform must block the address in its tenant (spec 000049, 000124). The tenant must not send a mail to a blocked address. A user with `subscribers.write` must be able to release a blocked address.

Reason: A full mailbox often recovers. An address that bounces again and again hurts the reputation of the sender (spec 000006).

Test: A test: the third soft bounce in a row blocks the address, and a release with `subscribers.write` ends the block.
