---
id: "000206"
title: The terms of the platform
kind: glossary
status: approved
owner: frederikbeimgraben
updated: 2026-12-04
implementation: null
scope:
  - specs/
---

# The terms of the platform

The terms of users, tenants, subscribers and campaigns. Each spec and the code must use each term only as its term spec tells. A spec must not use "person" when it means a user or a subscriber.

## Diagram

```mermaid
flowchart LR
    User
    Tenant
    Role
    Permission
    RoleAssignment[Role assignment]
    GroupMapping[Group mapping]
    AgentToken[Agent token]
    Subscriber
    List
    Subscription
    Consent
    ConsentText[Consent text]
    Tag
    Segment
    Campaign
    Template
    Release
    MailAccount[Mail account]
    Suppression
    Ticket
    TagRule[Tag rule]
    Field[Subscriber field]
    FieldValue[Field value]
    FormField[Form field]
    Role -- gives --> Permission
    User -- holds --> RoleAssignment
    RoleAssignment -- gives --> Role
    RoleAssignment -- applies in --> Tenant
    GroupMapping -- makes --> RoleAssignment
    User -- owns --> AgentToken
    Tenant -- owns --> Subscriber
    Tenant -- owns --> List
    Tenant -- owns --> Campaign
    Tenant -- owns --> Template
    Tenant -- owns --> ConsentText
    Tenant -- owns --> Ticket
    Tenant -- sends through --> MailAccount
    Subscriber -- has --> Subscription
    Subscription -- goes to --> List
    Consent -- proves --> Subscription
    Consent -- agrees to --> ConsentText
    Subscriber -- has --> Tag
    Segment -- selects by --> Tag
    Campaign -- uses --> Template
    Campaign -- goes to --> List
    Segment -- limits --> Campaign
    Release -- allows --> Campaign
    User -- gives --> Release
    Subscriber -- writes --> Ticket
    Ticket -- answers --> Campaign
    TagRule -- sets --> Tag
    Suppression -- blocks --> Subscriber
    Tenant -- owns --> Field
    Subscriber -- has --> FieldValue
    FieldValue -- belongs to --> Field
    List -- asks through --> FormField
    FormField -- shows --> Field
    Segment -- selects by --> FieldValue
```

## Terms

| Term | Spec |
| --- | --- |
| User | (spec 000175) |
| Tenant | (spec 000176) |
| Role | (spec 000177) |
| Permission | (spec 000178) |
| Role assignment | (spec 000179) |
| Group mapping | (spec 000180) |
| Agent token | (spec 000181) |
| Subscriber | (spec 000182) |
| List | (spec 000183) |
| Subscription | (spec 000184) |
| Consent | (spec 000185) |
| Consent text | (spec 000186) |
| Tag | (spec 000187) |
| Segment | (spec 000188) |
| Campaign | (spec 000189) |
| Template | (spec 000190) |
| Release | (spec 000191) |
| Mail account | (spec 000192) |
| Suppression | (spec 000193) |
| Ticket | (spec 000194) |
| Tag rule | (spec 000195) |
| Subscriber field | (spec 000208) |
| Field value | (spec 000209) |
| Form field | (spec 000210) |

Reason: Each spec and each code name uses the same word for the same meaning.

Test: `spezi check`.
