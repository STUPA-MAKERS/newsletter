---
id: "000089"
title: The terms of the platform
kind: structure
status: approved
owner: frederikbeimgraben
updated: 2026-12-01
diagram: class
implementation: null
scope:
  - backend
---

# The terms of the platform

Each spec and the code must use the terms of this diagram as the table tells. A spec must not use "person" when it means a user or a subscriber. The data model of the backend must agree with the diagram.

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
| `User` | - | A person who works in the platform and logs in through OIDC (spec 000010). |
| `Tenant` | - | One organization that sends newsletters in its own name. |
| `Role` | - | A named set of permissions, global or for one tenant (spec 000011). |
| `Permission` | - | The right to do one function, for example `campaign.release`. |
| `RoleAssignment` | - | The link of one user to one role, from a group mapping or by hand (spec 000019). |
| `GroupMapping` | - | The link of one OIDC group to one role (spec 000016). |
| `AgentToken` | - | A token of a user for the API, with a scope and an end time (spec 000075). |
| `Subscriber` | - | One mail address in one tenant that gets mail and does not log in (spec 000008, 000087). |
| `List` | - | A group of subscriptions of a tenant. A public list has a signup form. A non-public list gets subscribers only through an import (spec 000025). |
| `Subscription` | - | The link of one subscriber to one list. It is active only after the confirm link (spec 000023). An ended subscription stays ended. A new signup makes a new subscription with its own consent. |
| `Consent` | - | The proof of one subscription: time, source, list and consent text (spec 000024). |
| `ConsentText` | - | One version of the consent text of a tenant (spec 000070). |
| `Tag` | - | A label on a subscriber, for example an event or an interest (spec 000021). |
| `Segment` | - | A filter of tags. It limits a campaign to the subscribers of its lists that match (spec 000022). |
| `Campaign` | - | One newsletter mail of a tenant to the subscribers of one or more lists. A subscriber of two lists gets it one time (spec 000039). |
| `Template` | - | The HTML layout of the mails of a tenant (spec 000028). |
| `Release` | - | The approval of a campaign by a second user before the send (spec 000033). |
| `MailAccount` | - | The SMTP account and the IMAP account of a tenant (spec 000040). |
| `Suppression` | - | A mail address that gets no campaign mail from any tenant (spec 000046). |
| `Ticket` | - | A reply of a subscriber to a campaign in the inbox of the tenant (spec 000050). |
| `TagRule` | - | A rule that sets a tag when a reply contains a word (spec 000054). |

Reason: The specs use "person", "user", "subscriber" and "member" for different people. Because of this, a rule was not clear (spec 000010).

Test: Review: each spec and each model of the backend uses only the terms of this table.
