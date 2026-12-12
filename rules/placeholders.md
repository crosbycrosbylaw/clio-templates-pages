---
title: Placeholders
---

A placeholder marks something that staff complete by hand after Clio generates the document. This rule finds placeholders written in a recognizable form: 306 findings in 81 templates.

## Why it matters

Placeholders decide how a document is used. If one remains, someone has to open the document in Word and finish it. If none remain, the document can go straight to PDF. Knowing where they are shows which templates still depend on hand editing.

## What the audit looks for

| Kind | Example | Templates | Uses |
| --- | --- | ---: | ---: |
| A choice between words | `Petitioner/Respondent`, `was/were` | 64 | 614 |
| A choice of pronoun | `his/her`, `he/she` | 34 | 163 |
| An optional plural | `child(ren)`, `attorney(s)` | 19 | 74 |
| A blank line | `______` | 20 | 52 |
| Text in square brackets | `[Mr./Ms./Mrs.]` | 14 | 34 |

One template can have several kinds. The most common placeholder by far is the choice between Petitioner and Respondent.

## How the audit decides

Each kind has a test, so that ordinary text is not reported by mistake:

- **Word choices, pronouns and blank lines** count only when some part of them is highlighted. Highlighting is how the templates already mark text to complete.
- **Optional plurals** always count.
- **Square brackets** count when highlighted, or when they hold 60 characters or fewer. Longer bracketed text is usually a note or a quotation.
- **`and/or` and `either/or`** never count.

Where one placeholder sits inside another, such as `[he/she]`, the audit reports the outer one once.

## Limits of the rule

The audit lists placeholders but does not name a replacement for them. It also does not report words in capitals, such as `DATE` or `NAME`, even when they are highlighted, because capitals and highlighting are also used for headings and for finished text.
