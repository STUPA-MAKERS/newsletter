---
id: "000207"
title: The terms of the inbox, the automations, the feeds and the submissions
kind: glossary
status: approved
owner: frederikbeimgraben
updated: 2026-12-04
implementation: null
scope:
  - specs/
---

# The terms of the inbox, the automations, the feeds and the submissions

The terms of the functions of the scope round. Each spec and the code must use each term only as its term spec tells.

## Diagram

```mermaid
flowchart LR
    Tenant
    User
    Ticket
    Campaign
    Note
    CannedResponse[Canned response]
    Automation
    Feed
    AutomaticNewsletter[Automatic newsletter]
    TrackingEvent[Tracking event]
    Submission
    Submitter
    NewsletterMail[Newsletter mail]
    SystemMail[System mail]
    Ticket -- has --> Note
    User -- writes --> Note
    Ticket -- goes to --> User
    Tenant -- owns --> CannedResponse
    Tenant -- owns --> Automation
    Tenant -- owns --> Feed
    Tenant -- owns --> AutomaticNewsletter
    Tenant -- owns --> Submission
    Tenant -- owns --> Ticket
    AutomaticNewsletter -- takes entries of --> Feed
    AutomaticNewsletter -- takes accepted --> Submission
    AutomaticNewsletter -- makes --> Campaign
    TrackingEvent -- counts --> Campaign
    Submitter -- sends --> Submission
    Campaign -- sends --> NewsletterMail
    Automation -- sends --> NewsletterMail
    Tenant -- sends --> SystemMail
```

## Terms

| Term | Spec |
| --- | --- |
| Tenant | (spec 000176) |
| User | (spec 000175) |
| Ticket | (spec 000194) |
| Campaign | (spec 000189) |
| Note | (spec 000196) |
| Canned response | (spec 000197) |
| Automation | (spec 000198) |
| Feed | (spec 000199) |
| Automatic newsletter | (spec 000200) |
| Tracking event | (spec 000201) |
| Submission | (spec 000202) |
| Submitter | (spec 000203) |
| Newsletter mail | (spec 000204) |
| System mail | (spec 000205) |

Reason: Each spec and each code name uses the same word for the same meaning.

Test: `spezi check`.
