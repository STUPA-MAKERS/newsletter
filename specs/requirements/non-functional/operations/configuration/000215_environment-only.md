---
id: "000215"
title: All configuration comes from environment variables
kind: non-functional
status: approved
owner: frederikbeimgraben
updated: 2026-12-06
implementation: null
scope:
  - backend
---

# All configuration comes from environment variables

The platform must read each setting of the deployment only from an environment variable. All these variables must have the same prefix. The platform must not read a configuration file.

Reason: The NixOS module and the OCI image set the configuration in the same way (spec 000005).

Test: Review.
