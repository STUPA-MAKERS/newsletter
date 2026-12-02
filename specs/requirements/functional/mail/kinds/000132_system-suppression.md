---
id: "000132"
title: A global suppression blocks each system mail except an answer to a ticket
kind: functional
status: approved
owner: frederikbeimgraben
updated: 2026-12-02
implementation: null
scope:
  - backend
---

# A global suppression blocks each system mail except an answer to a ticket

After a hard bounce or a complaint, the platform must not send a system mail to that address (spec 000046). An answer to a ticket (spec 000097) must still go to the address.

Reason: A bounce of a confirm mail hurts the reputation like a bounce of a campaign. A reply came from the address, so the address works.

Test: A test of the send queue: a confirm mail to a suppressed address stays unsent, an answer to a ticket goes out.
