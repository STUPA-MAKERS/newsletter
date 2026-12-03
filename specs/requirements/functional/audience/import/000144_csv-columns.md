---
id: "000144"
title: The CSV import maps columns to fields
kind: functional
status: approved
owner: frederikbeimgraben
updated: 2026-12-02
implementation: null
scope:
  - backend
---

# The CSV import maps columns to fields

Before a CSV import, the user must map each column of the file. A column must map to the mail address, the name, the language, a field of the tenant or no data (spec 000137, 000138). The import must leave a wrong select value empty. It must set the default language of the tenant for an empty or unknown language (spec 000071).

Reason: Old distribution lists often contain the name, the language or the course of study. Without a map, the import loses this data.

Test: A test with a CSV file with mapped columns, a column without a map, a wrong select value and an unknown language.
