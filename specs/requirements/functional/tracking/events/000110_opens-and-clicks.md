---
id: "000110"
title: The platform counts the opens and the clicks of a campaign
kind: functional
status: approved
owner: frederikbeimgraben
updated: 2026-12-02
implementation: null
scope:
  - backend
---

# The platform counts the opens and the clicks of a campaign

The platform must count the opens of a campaign mail with an image and the clicks with a redirect link. The platform must count them only when the consent text of the subscription allows this count (spec 000070).

Reason: A tenant must know which content its subscribers read.

Test: A test with a consent text that allows the count and a test with a consent text that does not allow it.
