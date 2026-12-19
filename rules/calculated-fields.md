---
title: Calculated fields
---

Some templates ask Word to work something out: whether to print "child" or "children", or which placeholder to show when information is missing. Word calls these instructions fields. The rules on this page check that Word is told to update them, that none asks for text, and that each prints in the format the templates use: 2 findings in 2 templates.

## Fields Word must update

The first rule finds templates that contain calculations but do not tell Word to update them when the document opens.

### Why it matters

When Clio generates a **PDF**, it works out each calculation, and the result is correct.

When Clio generates a **Word document**, it leaves the calculation for Word. Until Word updates the fields, the document shows whatever result was saved in the template, which may be wrong for the matter. A setting in the template tells Word to offer the update as soon as the document is opened.

!!! note "What staff see"
    When a document with this setting is opened, Word asks whether to update its fields. Choose **Yes**. The calculated text is then correct.

### Where things stand

Eight templates contain calculations of this kind. Seven have the setting:

- Entry of Appearance
- Notice of Filing
- Notice of Motion
- Petition for Dissolution of Marriage - with Children
- Petition for Temporary Allocation of Parenting Time
- Petition for Temporary Child Support and Maintenance
- Petition for Temporary Sole and Exclusive Possession of the Marital Residence

One does not: Letter to Client - Introductory Welcome. When a matter has no case number, or no Petitioner or Respondent name, the Word version shows nothing where the placeholder belongs.

**Correction:** turn the setting on.

More templates will need it under this proposal, because the [children](../migration/children.md) wording is calculated in the same way.

## Fields that ask for text

A field can ask for text whenever Word updates the fields; Word calls these FILLIN and ASK fields. In a template that Clio fills, the question comes back each time staff update the fields. The audit reports each one.

One template has one: Probate - Waiver and Appearance, just before the respondent's name. It prints nothing as generated.

**Correction:** delete the field.

## Field formats

A field can carry a switch that sets how its result prints: `\@ "MMMM d, yyyy"` prints a date as March 1, 2025, and `\* Upper` prints text in capitals. The audit holds each kind of field to the switches the templates use for it today, and reports any other:

| Field | What it prints | Switches allowed |
| --- | --- | --- |
| DATE | Today's date | The firm's two date formats (see [Dates](dates.md#formats-in-words-date-field)) |
| PAGE | The page number | Arabic numerals |
| NUMPAGES | The number of pages | None |
| QUOTE | The text it holds | Capitals |
| `=` | A calculated number | A whole number, a number in words, a capital first letter |
| IF | One text or another | None |

Word's `\* MERGEFORMAT`, which keeps a field's formatting when it updates, is allowed on any field. No template has a switch outside these today.
