---
title: Placeholders
---

A placeholder marks something that staff complete by hand after Clio generates the document. The standard writes every placeholder, and every instruction to staff, in one of a few forms, each in its own highlight colour. This rule finds text written in any other form: 1,107 findings in 92 templates.

## Why it matters

Placeholders decide how a document is used. If one remains, someone has to open the document in Word and finish it. If none remain, the document can go straight to PDF. When every placeholder takes the same few forms, staff can find each one at a glance, and the audit can tell a finished template from one that still needs work.

## The standard

### Placeholders

| Kind | Example | Use | Highlight |
| --- | --- | --- | --- |
| Label | `[DATE]` | One word in capitals for what staff type in; a number can follow it | Yellow |
| Option | `[his|her]` | The choices staff pick from | Yellow |
| Description | `[name of pleading]` | A description, in lower case, of what staff write | Yellow |
| Blank | `[BLANK]` | A blank that no field can name, which staff fill in | Gray |

A value that is most often right is typed in full and highlighted violet. Staff check it, then remove the highlight. The firm's county in a notary venue is the example today; see [Typed values](typed-values.md#notary-venues).

### Instructions to staff

An instruction tells staff what to do with the text around it. It is highlighted turquoise, and its parts are joined by spaces that Word never breaks a line at, so an instruction always reads on one line.

| Instruction | What staff do |
| --- | --- |
| `[ IF : children ]` … `[ END : children ]` | Keep the text between the two, or delete it |
| `[ CHOICE : name ]` `[ WHEN : case ]` … `[ OTHERWISE ]` … `[ END : name ]` | Keep the passage for the case that applies, and delete the others |
| `[ NOTE : … ]` | Read the note to staff |

Each section closes with `END` and the name it opened with, so the end of a section is clear even when one sits inside another. `WHEN` and `OTHERWISE` appear only inside a `CHOICE`, and `OTHERWISE`, the passage for every other case, comes last. Instructions are deleted, with any passages not kept, before a document is finished.

## What the audit looks for

The rule reports every placeholder or instruction written in a form the standard replaces, and names the form it becomes. Text already in the standard's form is not reported, as long as it is highlighted from end to end in its kind's colour.

| Former form | Example | Becomes | Templates | Findings | Uses |
| --- | --- | --- | ---: | ---: | ---: |
| Yellow text in no other form | A past case's value, an optional passage | A label, option, description or instruction | 69 | 316 | 517 |
| A choice with a slash | `Petitioner/Respondent`, `his/her` | An option | 65 | 243 | 825 |
| Highlighted capitals | `DATE`, `CASE NUMBER` | A label or description | 60 | 204 | 416 |
| Turquoise text that is not an instruction | `OR`, `***IF REFUND***` | An instruction or option | 35 | 200 | 324 |
| A blank line | `______` | A label, description or blank | 20 | 45 | 52 |
| A number mask | `$####.##` | A label | 21 | 35 | 120 |
| An optional plural | `child(ren)` | An option | 20 | 29 | 77 |
| Square brackets in another form | `[Mr./Ms./Mrs.]` | A label, option or description | 14 | 22 | 34 |
| Capitals with no highlight | `On DATE` | A label | 9 | 11 | 21 |
| Red text | A warning to staff | A note | 1 | 2 | 2 |
| **Total** | | | **92** | **1,107** | **2,388** |

One template can have several forms. The most common placeholder by far is the choice between Petitioner and Respondent.

## How the audit decides

Each form has a test, so that ordinary text is not reported by mistake:

- **Slash choices, capitals, blank lines, number masks and square brackets** count when some part of them is highlighted, since highlighting is how the templates already mark text to complete.
- **Optional plurals** always count.
- **Square brackets with no highlight** count when they hold 58 characters or fewer. Longer bracketed text is usually a note or a quotation.
- **Capitals with no highlight** count only for the fill-in words the templates use, such as `DATE` or `NAME`, and only after lower-case text or punctuation, so that headings are not reported.
- **`and/or`, `either/or` and `n/a`** never count, nor do abbreviations such as `ILCS`.

Where one placeholder sits inside another, such as `[he/she]`, the audit reports the outer one once.

## Instructions out of order

A second rule checks that instructions in the standard's form are in order: every section that opens also closes, with the same name; nothing closes that never opened; and `WHEN` and `OTHERWISE` sit only inside a `CHOICE`, with `OTHERWISE` last. No template has this problem today.

## Limits of the rule

The audit names the form each finding becomes, but not its words. Which label replaces a highlighted value, and whether highlighted text is a real value left over from a past case, needs a person to read it.
