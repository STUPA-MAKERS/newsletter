---
id: "000145"
title: The data of a subscriber
kind: structure
status: approved
owner: frederikbeimgraben
updated: 2026-12-02
diagram: class
implementation: null
scope:
  - backend
---

# The data of a subscriber

Each spec and the code must use the terms of this diagram as the table tells. This diagram adds terms to the glossary (spec 000089). The data model of the backend must agree with the diagram.

## Diagram

```mermaid
classDiagram
  class Tenant
  class Subscriber
  class List
  class Segment
  class Field
  class FieldValue
  class FormField

  Tenant "1" *-- "*" Field : owns
  Subscriber "1" *-- "*" FieldValue : has
  FieldValue "*" --> "1" Field : of
  List "1" *-- "*" FormField : shows in its signup form
  FormField "*" --> "1" Field : asks for
  Segment "*" --> "*" Field : filters by
```

## Elements

| Element | Path | Meaning |
| --- | --- | --- |
| `Tenant` | - | As in the glossary (spec 000089). |
| `Subscriber` | - | As in the glossary (spec 000089). It has a mail address, an optional name and a language (spec 000137). |
| `List` | - | As in the glossary (spec 000089). |
| `Segment` | - | As in the glossary (spec 000089). It filters by tags and by the values of select fields (spec 000022). |
| `Field` | - | A subscriber field of a tenant: a text field or a select field with fixed values (spec 000138). |
| `FieldValue` | - | The value of one field for one subscriber (spec 000141, 000142). |
| `FormField` | - | One field in the signup form of one public list, required or optional (spec 000139). |

Reason: The subscriber fields need terms. The glossary has the maximum number of elements of one diagram.

Test: Review: each spec and each model of the backend uses only the terms of this table and of the glossary.
