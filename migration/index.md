---
title: What changes
---

The standard changes which Clio fields the templates use. These pages list every change and show what each old tag or typed detail becomes. Nothing described here has been changed in Clio yet, except where a page says that a field was deleted earlier or already exists.

## Kinds of change

| Kind | Meaning |
| --- | --- |
| **Add** | The standard introduces a field and the templates start using it |
| **Use** | The field already exists in Clio and replaces typed text or another field |
| **Retire** | Templates stop using the field, and it is removed from Clio |
| **Convert** | The field stays, but changes from typed text to a dropdown list |

## Summary

| Area | Add | Use | Retire | Convert |
| --- | ---: | ---: | ---: | ---: |
| [Firm details](firm-details.md) | | 6 | | |
| [Staff and attorneys](staff-and-attorneys.md) | | 5 | 3 | |
| [Parties and court](parties-and-court.md) | | 2 | 3 | 2 |
| [Children](children.md) | 6 | | 38 | |
| **Total** | **6** | **13** | **44** | **2** |

*Judicial Circuit* is counted twice: the templates use it in place of an older field, and it converts to a dropdown list.

Most of the retired fields are for children: six sets of six fields, which six linked contacts replace.

## How to read the tables

- A `#` in a field name stands for the numbers 1 to 6. `Child #` means Child 1 through Child 6.
- **Templates** is how many templates use the old tag or typed text today. **Uses** is how many times it appears in them.
- Counts are from the [audit](../rules/index.md) of December 11, 2026, which covered 97 templates.

## Information the new tags depend on

A merge tag prints what Clio holds. Where a new tag reads a different place from the old one, that place has to be filled in first, or the tag prints nothing.

| New source | What has to be filled in |
| --- | --- |
| Attorney's bar number | The bar number on each attorney's Clio user profile |
| Responsible staff | The responsible staff member on each matter |
| Opposing counsel | The *Opposing Counsel* contact on each matter that has one |
| Child contacts | A contact for each child, linked to the matter, with date of birth, initials and sex |
