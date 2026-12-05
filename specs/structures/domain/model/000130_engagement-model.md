---
id: "000130"
title: The data model of the inbox, the automations, the feeds and the submissions
kind: structure
status: approved
owner: frederikbeimgraben
updated: 2026-12-04
diagram: class
implementation: null
scope:
  - backend
---

# The data model of the inbox, the automations, the feeds and the submissions

The data model of the backend must agree with the diagram. Each element is a term of a glossary (spec 000206, 000207).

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
| `Tenant` | - | The term (spec 000176). |
| `User` | - | The term (spec 000175). |
| `Ticket` | - | The term (spec 000194). A ticket is open or done (spec 000099). |
| `Campaign` | - | The term (spec 000189). |
| `Note` | - | The term (spec 000196). |
| `CannedResponse` | - | The term (spec 000197). |
| `Automation` | - | The term (spec 000198). |
| `Feed` | - | The term (spec 000199). |
| `AutomaticNewsletter` | - | The term (spec 000200). |
| `TrackingEvent` | - | The term (spec 000201). |
| `Submission` | - | The term (spec 000202). |
| `Submitter` | - | The term (spec 000203). |
| `NewsletterMail` | - | The term (spec 000204). |
| `SystemMail` | - | The term (spec 000205). |

Reason: The term specs tell what each term means. The diagram holds the relations and the numbers of the data model.

Test: Review: each model of the backend agrees with the diagram.
