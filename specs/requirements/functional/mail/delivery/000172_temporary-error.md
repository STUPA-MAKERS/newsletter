---
id: "000172"
title: A temporary SMTP error retries the mail for 24 hours
kind: functional
status: approved
owner: frederikbeimgraben
updated: 2026-12-03
implementation: null
scope:
  - backend
---

# A temporary SMTP error retries the mail for 24 hours

After a temporary SMTP error (code 4xx), the send queue must send the mail again. The pauses between the tries must be 5 minutes, 15 minutes and then 1 hour. After 24 hours without success, the mail must get the status failed.

Reason: Mail servers often refuse a mail for a short time, for example with greylisting. A later try then arrives.

Test: A test with a clock and a test SMTP server that answers 4xx. The tries come at the given times. The mail fails after 24 hours.
