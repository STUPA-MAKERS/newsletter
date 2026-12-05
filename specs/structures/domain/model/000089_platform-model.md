---
id: "000089"
title: The data model of the platform
kind: structure
status: approved
owner: frederikbeimgraben
updated: 2026-12-04
diagram: class
implementation: null
scope:
  - backend
---

# The data model of the platform

The data model of the backend must agree with the diagram. Each element is a term of the glossary of the platform (spec 000206).

## Diagram

```mermaid
classDiagram
  class User
  class Tenant
  class Role
  class Permission
  class RoleAssignment
  class GroupMapping
  class AgentToken
  class Subscriber
  class List
  class Subscription
  class Consent
  class ConsentText
  class Tag
  class Segment
  class Campaign
  class Template
  class Release
  class MailAccount
  class Suppression
  class Ticket
  class TagRule

  Role "1" o-- "*" Permission : gives
  User "1" -- "*" RoleAssignment : holds
  RoleAssignment "*" --> "1" Role : gives
  RoleAssignment "*" --> "0..1" Tenant : applies in
  GroupMapping "1" --> "*" RoleAssignment : makes
  User "1" -- "*" AgentToken : owns

  Tenant "1" *-- "*" Subscriber : owns
  Tenant "1" *-- "*" List : owns
  Tenant "1" *-- "*" Campaign : owns
  Tenant "1" *-- "*" Template : owns
  Tenant "1" *-- "1" MailAccount : sends and receives through
  Tenant "1" *-- "*" ConsentText : owns
  Tenant "1" *-- "*" Ticket : owns

  Subscriber "1" -- "*" Subscription : has
  Subscription "*" --> "1" List : to
  Subscription "1" *-- "1" Consent : proves
  Consent "*" --> "1" ConsentText : agrees to
  Subscriber "*" -- "*" Tag : has
  Segment "*" --> "*" Tag : by

  Campaign "*" --> "1" Template : uses
  Campaign "*" --> "1..*" List : goes to
  Campaign "*" --> "0..1" Segment : limited by
  Campaign "1" -- "0..1" Release : has
  Release "*" --> "1" User : given by

  Ticket "*" --> "1" Subscriber : from
  Ticket "*" --> "1" Campaign : answers
  TagRule "*" --> "1" Tag : sets
  Suppression ..> Subscriber : blocks the address of
```

## Elements

| Element | Path | Meaning |
| --- | --- | --- |
| `User` | - | The term (spec 000175). |
| `Tenant` | - | The term (spec 000176). |
| `Role` | - | The term (spec 000177). |
| `Permission` | - | The term (spec 000178). |
| `RoleAssignment` | - | The term (spec 000179). |
| `GroupMapping` | - | The term (spec 000180). |
| `AgentToken` | - | The term (spec 000181). |
| `Subscriber` | - | The term (spec 000182). |
| `List` | - | The term (spec 000183). |
| `Subscription` | - | The term (spec 000184). |
| `Consent` | - | The term (spec 000185). |
| `ConsentText` | - | The term (spec 000186). |
| `Tag` | - | The term (spec 000187). |
| `Segment` | - | The term (spec 000188). |
| `Campaign` | - | The term (spec 000189). |
| `Template` | - | The term (spec 000190). |
| `Release` | - | The term (spec 000191). |
| `MailAccount` | - | The term (spec 000192). |
| `Suppression` | - | The term (spec 000193). |
| `Ticket` | - | The term (spec 000194). |
| `TagRule` | - | The term (spec 000195). |

Reason: The term specs tell what each term means. The diagram holds the relations and the numbers of the data model.

Test: Review: each model of the backend agrees with the diagram.
