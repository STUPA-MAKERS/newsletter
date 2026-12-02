---
id: "000099"
title: A ticket is open or done
kind: functional
status: approved
owner: frederikbeimgraben
updated: 2026-12-02
implementation: null
scope:
  - backend
---

# A ticket is open or done

A ticket must have the status `open` or `done`. A user with `inbox.write` must be able to set the status. A new reply of the subscriber must set the status of the ticket to `open`.

Reason: The team must see which tickets need an answer.

Test: A test with a sample reply to a done ticket.
