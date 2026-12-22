---
title: Dates
summary: A typed date prints the same in every document and a short-form tag prints in a format the firm doesn't use, so these rules hold every date to the firm's two formats and to a source that changes with the document.
authors: [Claude Opus 5.5]
date: 2026-12-21
---

> Counts on this page were last updated December 21, 2026.

These rules find dates that print the same in every document, and dates that print in a format other than the firm's: 50 findings in 32 templates, and 2 more that the firm lets stand.

A full date prints as *March 1, 2025*, and a year on its own as *2025*. Word's date field prints dates this way in every template that uses it today, and so does the `.Verbose` form of a Clio date tag.

## Typed Dates

### Rule

The audit reports each date or year typed as plain text.

### Importance

A date or year typed as text prints the same in every document. A letter with a typed date carries it into every letter generated from the template, and a date line that reads `____ day of ________, 2024` prints that year long after it has passed.

### Standing

33 findings in 22 templates. Two dates in POA for Property stand, because they're part of the form's statutory text.

### Remediation

- Today's date, as in a letter's date line: Word's date field, as the other letters and agreements use.
- A date line that leaves the day and month blank: leave the year blank too, `20___`.
- A date that belongs to the case, such as the date of an incident: the `[DATE]` placeholder.

## Clio's Date Tag

### Rule

The audit reports each use of Clio's `<< Date.Verbose >>` tag for today's date.

### Standing

Three letters print today's date with the tag: 201k Letter, Letter to Client - Introductory Welcome and Letter to Client - Regarding Discovery. The other templates that print today's date use Word's date field, except where the date is typed, which the rule above reports.

### Remediation

Word's date field, as everywhere else.

Word's date field has two limits, both found by testing on the firm's test matter:

- A Word document shows the current date each time it's opened, so the copy to keep is the PDF.
- Clio works out the date for a PDF in Coordinated Universal Time. A PDF generated after 6 PM Central time (7 PM during daylight saving time) is dated the next day.

## Dates in Clio's Short Form

### Rule

A Clio date tag with no suffix prints the date as `03/01/2025`. The audit reports each one.

### Standing

14 tags in 8 templates: the children's dates of birth, the date of marriage and the parties' dates of birth. The templates are both Marital Settlement Agreements, NOR Our Client Auto Ins, NOR Our Client Medical Ins, PI Ins NOR, Parenting Plan, Petition for Guardianship of Minor Child and Probate - Petition For Temporary and Plenary Guardianship.

### Remediation

Add `.Verbose` to each tag. `<< Matter.CustomField.DateOfMarriage >>` becomes `<< Matter.CustomField.DateOfMarriage.Verbose >>` and prints March 1, 2025.

## Formats in Word's Date Field

### Rule

A Word date field carries its format with it. The audit checks each one against the firm's two formats, a full date and a year on its own, and reports any other.

### Standing

Every date field in the templates matches today.
