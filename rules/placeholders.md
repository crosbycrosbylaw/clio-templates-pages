---
title: Placeholders
summary: Staff can only find what's left to complete if every placeholder takes the same few forms, so these rules hold each placeholder and instruction to the standard's forms and colours.
authors: [Zayn Ramdass, Claude Opus 5.5]
date: 2026-12-21
---

> Counts on this page were last updated December 21, 2026.

A placeholder marks something that staff complete by hand after Clio generates the document. The standard writes every placeholder, and every instruction to staff, in one of a few forms, each in its own highlight colour. These rules find text written in any other form, and instructions that are out of order: 1,107 findings in 92 templates.

## Placeholder Forms

### Rule

#### Placeholders

| Kind        | Example              | Use                                                                 | Highlight |
|-------------|----------------------|---------------------------------------------------------------------|-----------|
| Label       | `[DATE]`             | One word in capitals for what staff type in; a number can follow it | Yellow    |
| Option      | `[his|her]`          | The choices staff pick from                                         | Yellow    |
| Description | `[name of pleading]` | A description, in lower case, of what staff write                   | Yellow    |
| Blank       | `[BLANK]`            | A blank that no field can name, which staff fill in                 | Gray      |

A value that's most often right is typed in full and highlighted violet. Staff check it, then remove the highlight. The firm's county in a notary venue is the example today; see [Notary Venues](/rules/typed-values.md#notary_venues).

#### Instructions to Staff

An instruction tells staff what to do with the text around it. It's highlighted turquoise, and its parts are joined by spaces that Word never breaks a line at, so an instruction always reads on one line.

| Instruction                                                                | What staff do |
|----------------------------------------------------------------------------|---------------|
| `[ IF : children ]` … `[ END : children ]`                                 | Keep the text between the two, or delete it |
| `[ CHOICE : name ]` `[ WHEN : case ]` … `[ OTHERWISE ]` … `[ END : name ]` | Keep the passage for the case that applies, and delete the others |
| `[ NOTE : … ]`                                                             | Read the note to staff |

Each section closes with `END` and the name it opened with, so the end of a section is clear even when one sits inside another. `WHEN` and `OTHERWISE` appear only inside a `CHOICE`, and `OTHERWISE`, the passage for every other case, comes last.

#### Tests

The rule reports every placeholder or instruction written in a form the standard replaces, and names the form it becomes. Text already in the standard's form isn't reported, as long as it's highlighted from end to end in its kind's colour.

Each form has a test, so that ordinary text isn't reported by mistake:

- **Slash choices, capitals, blank lines, number masks and square brackets** count when some part of them is highlighted, since highlighting is how the templates already mark text to complete.
- **Optional plurals** always count.
- **Square brackets with no highlight** count when they hold 58 characters or fewer. Longer bracketed text is usually a note or a quotation.
- **Capitals with no highlight** count only for the fill-in words the templates use, such as `DATE` or `NAME`, and only after lower-case text or punctuation, so that headings aren't reported.
- **`and/or`, `either/or` and `n/a`** never count, nor do abbreviations such as `ILCS`.

Where one placeholder sits inside another, such as `[he/she]`, the audit reports the outer one once.

### Importance

Placeholders decide how a document is used. If one remains, someone has to open the document in Word and finish it. If none remain, the document can go straight to PDF. When every placeholder takes the same few forms, staff can find each one at a glance, and the audit can tell a finished template from one that still needs work.

### Standing

| Former form                               | Example                                  | Becomes                                     | Templates | Findings  | Uses |
|-------------------------------------------|------------------------------------------|---------------------------------------------|----------:|----------:|-----:|
| Yellow text in no other form              | A past case's value, an optional passage | A label, option, description or instruction | 69        | 316       | 517  |
| A choice with a slash                     | `Petitioner/Respondent`, `his/her`       | An option                                   | 65        | 243       | 825  |
| Highlighted capitals                      | `DATE`, `CASE NUMBER`                    | A label or description                      | 60        | 204       | 416  |
| Turquoise text that isn't an instruction  | `OR`, `***IF REFUND***`                  | An instruction or option                    | 35        | 200       | 324  |
| A blank line                              | `______`                                 | A label, description or blank               | 20        | 45        | 52   |
| A number mask                             | `$####.##`                               | A label                                     | 21        | 35        | 120  |
| An optional plural                        | `child(ren)`                             | An option                                   | 20        | 29        | 77   |
| Square brackets in another form           | `[Mr./Ms./Mrs.]`                         | A label, option or description              | 14        | 22        | 34   |
| Capitals with no highlight                | `On DATE`                                | A label                                     | 9         | 11        | 21   |
| Red text                                  | A warning to staff                       | A note                                      | 1         | 2         | 2    |
| **Total**                                 |                                          |                                             | **92**    | **1,107** | **2,388** |

One template can have several forms. The most common placeholder by far is the choice between Petitioner and Respondent.

### Remediation

Each finding becomes the form the table names. The audit names the form, but not its words: which label replaces a highlighted value, and whether highlighted text is a real value left over from a past case, needs a person to read it.

## Instructions Out of Order

### Rule

Instructions in the standard's form have to be in order: every section that opens also closes, with the same name; nothing closes that never opened; and `WHEN` and `OTHERWISE` sit only inside a `CHOICE`, with `OTHERWISE` last.

### Standing

No template has this problem today.
