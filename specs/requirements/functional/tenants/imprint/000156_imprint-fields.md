---
id: "000156"
title: The imprint has fixed fields
kind: functional
status: approved
owner: frederikbeimgraben
updated: 2026-12-03
implementation: null
scope:
  - backend
---

# The imprint has fixed fields

A user with `tenant.settings` must be able to set the imprint of the tenant in fixed fields. The name, the address, the representative and the e-mail address must have a value. The phone number, the register entry and the VAT ID must be optional.

Reason: Fixed fields let the platform check the imprint before the first send (spec 000056). Each mail shows the imprint in the same layout (spec 000032, 000134).

Test: An API test with and without each required field, and with and without `tenant.settings`.
