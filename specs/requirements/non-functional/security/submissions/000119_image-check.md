---
id: "000119"
title: The platform checks each image of a submission
kind: non-functional
status: approved
owner: frederikbeimgraben
updated: 2026-12-02
implementation: null
scope:
  - backend
  - deploy
---

# The platform checks each image of a submission

The platform must scan each image of a submission with ClamAV. Then it must decode the image and encode it again without its metadata. The platform must reject an image when a step fails.

Reason: A submitter does not log in. An image can contain malware or the location of the submitter.

Test: A test with the EICAR test file, a broken image and an image with GPS data.
