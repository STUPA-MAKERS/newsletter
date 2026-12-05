---
id: "000145"
title: The data of a subscriber
kind: structure
status: approved
owner: frederikbeimgraben
updated: 2026-12-04
diagram: class
implementation: null
scope:
  - backend
---

# The data of a subscriber

The data model of the backend must agree with the diagram. Each element is a term of the glossary of the platform (spec 000206).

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
| `Tenant` | - | The term (spec 000176). |
| `Subscriber` | - | The term (spec 000182). It has a mail address, an optional name and a language (spec 000137). |
| `List` | - | The term (spec 000183). |
| `Segment` | - | The term (spec 000188). It filters by tags and by the values of select fields (spec 000022). |
| `Field` | - | The term (spec 000208). |
| `FieldValue` | - | The term (spec 000209). |
| `FormField` | - | The term (spec 000210). |

Reason: The subscriber fields need a data model. The term specs tell what each term means.

Test: Review: each model of the backend agrees with the diagram.
