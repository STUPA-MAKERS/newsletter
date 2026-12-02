---
id: "000118"
title: A submission accepts JPEG, PNG, WebP and HEIC
kind: functional
status: approved
owner: frederikbeimgraben
updated: 2026-12-02
implementation: null
scope:
  - backend
---

# A submission accepts JPEG, PNG, WebP and HEIC

The submission form must accept only images in JPEG, PNG, WebP and HEIC. The platform must convert a HEIC image to JPEG.

Reason: Many phones store photos in HEIC, but many mail clients cannot show HEIC.

Test: A test with each format and a test with an SVG image.
