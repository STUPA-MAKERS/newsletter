---
id: "000130"
title: The terms of the inbox, the automations, the feeds and the submissions
kind: structure
status: approved
owner: frederikbeimgraben
updated: 2026-12-02
diagram: class
implementation: null
scope:
  - backend
---

# The terms of the inbox, the automations, the feeds and the submissions

Each spec and the code must use the terms of this diagram as the table tells. This diagram adds terms to the glossary (spec 000089). The data model of the backend must agree with the diagram.

## Diagram

```mermaid
classDiagram
  class Tenant
  class User
  class Ticket
  class Campaign
  class Note
  class CannedResponse
  class Automation
  class Feed
  class AutomaticNewsletter
  class TrackingEvent
  class Submission
  class Submitter
  class NewsletterMail
  class SystemMail

  Ticket "1" *-- "*" Note : has
  Note "*" --> "1" User : written by
  Ticket "*" --> "0..1" User : assigned to
  Tenant "1" *-- "*" CannedResponse : owns
  Tenant "1" *-- "*" Automation : owns
  Tenant "1" *-- "*" Feed : owns
  Tenant "1" *-- "*" AutomaticNewsletter : owns
  AutomaticNewsletter "*" --> "*" Feed : takes entries of
  AutomaticNewsletter "*" --> "*" Submission : takes accepted
  AutomaticNewsletter "1" --> "*" Campaign : makes
  TrackingEvent "*" --> "1" Campaign : counts
  Tenant "1" *-- "*" Submission : owns
  Submission "*" --> "1" Submitter : sent by
  Campaign "1" --> "*" NewsletterMail : sends
  Automation "1" --> "*" NewsletterMail : sends
  Tenant "1" --> "*" SystemMail : sends
```

## Elements

| Element | Path | Meaning |
| --- | --- | --- |
| `Tenant` | - | As in the glossary (spec 000089). |
| `User` | - | As in the glossary (spec 000089). |
| `Ticket` | - | As in the glossary (spec 000089). A ticket is open or done (spec 000099). |
| `Campaign` | - | As in the glossary (spec 000089). |
| `Note` | - | An internal text of a user on a ticket. The subscriber does not get it (spec 000101). |
| `CannedResponse` | - | A prepared text of a tenant that a user inserts into an answer (spec 000098). |
| `Automation` | - | A sequence of steps that starts for one subscriber on a trigger (spec 000102, 000103). |
| `Feed` | - | An RSS feed or a JSON feed that is a content source of a tenant (spec 000105). |
| `AutomaticNewsletter` | - | A setup that makes a campaign from new entries at a fixed weekday and time (spec 000106). |
| `TrackingEvent` | - | One open or one click of a campaign mail, without a link to the subscriber (spec 000111). |
| `Submission` | - | Content that a submitter sends to a tenant through the submission form (spec 000113). |
| `Submitter` | - | A person who sends a submission. A submitter does not log in and is not a subscriber or a user (spec 000113). |
| `NewsletterMail` | - | A mail of a campaign, a mail of an automation or the welcome mail of a list. It follows the rules of a campaign mail (spec 000131). |
| `SystemMail` | - | Each other mail of the platform, for example a confirm mail or an answer to a ticket (spec 000132, 000133, 000134, 000135, 000136). |

Reason: The new functions of the scope round need terms. The glossary has the maximum number of elements of one diagram.

Test: Review: each spec and each model of the backend uses only the terms of this table and of the glossary.
