---
title: Migration
summary: Guidelines surrounding aspects of the proposal involving changes to what and how information is stored in Clio.
authors: [Zayn Ramdass, Claude Opus 5.5]
date: 2026-12-21
---

Most of the requirements for the migration can be met through changes to custom fields, whether that be the fields themselves or how data is stored for a field. There are additionally a few optional items kept separate since their necessity is either unrelated to the proposal itself, or is conditioned on the acceptance of supplemental pieces of the proposal.

> Note: While matter custom fields are always qualified as `Matter.<x>`, contact custom fields are harder to express as a generic. For convenience, the form `[Contact].<x>` is used in this section and it expresses a contact-level custom field, applicable across all field data stored as a contact type.

## Custom Fields

> Counts in this section were last updated December 21, 2026.

The standard changes which Clio fields the templates use.
These pages list every change and show what each old tag or typed detail becomes.
Unless stated otherwise, nothing described has been changed in Clio yet.

### Modalities

| Kind        | Meaning |
|-------------|---------|
| **Add**     | The standard introduces a field and the templates start using it |
| **Use**     | The field already exists in Clio and replaces typed text or another field |
| **Retire**  | Templates stop using the field, and it's removed from Clio |
| **Convert** | The field stays, but changes from typed text to a dropdown list |

### Overview

| Area                                          | Add   | Use    | Retire | Convert |
|-----------------------------------------------|------:|-------:|-------:|--------:|
| [Firm details](firm-details.md)               |       | 6      |        |         |
| [Staff and attorneys](staff-and-attorneys.md) |       | 5      | 3      |         |
| [Parties and court](parties-and-court.md)     |       | 2      | 3      | 2       |
| [Children](children.md)                       | 6     |        | 38     |         |
| **Total**                                     | **6** | **13** | **44** | **2**   |

**Remarks:**

- *Judicial Circuit* is counted twice; the templates use it in place of an older field, and it converts to a dropdown list.
- Most retired fields are related to moving child information into contacts.

### Orientation

- A `#` in a field name stands for the numbers 1 to 6.
- `Child #` means Child 1 through Child 6.
- **Templates** is how many templates use the old tag or typed text today.
- **Uses** is how many times it appears in them.

### Dependencies

Merge tags are bound to custom field names, so when custom fields change then merge tags need to be updated.

| Field                 | Value                                                                                 | Exists | Filled |
|-----------------------|---------------------------------------------------------------------------------------|--------|--------|
| Attorney's bar number | The bar number on each attorney's Clio user profile                                   | Yes    | Yes    |
| Responsible staff     | The responsible staff member on each matter                                           | Yes    | No     |
| Opposing counsel      | The *Opposing Counsel* contact on each matter that has one                            | Yes    | No     |
| Child contacts        | A contact for each child, linked to the matter, with date of birth, initials, and sex | Yes    | No     |

## Additional Recommendations

A few items surfaced during the audit aren't required by the migration, but they're cheapest to settle while the templates are being changed: the venues on section 1-109 certifications, the checkboxes that come pre-ticked, the two Parenting Plans, and which templates the firm still needs. They're collected in [Recommendations](/outlook/recommendations.md).

## Using Accelerators

Accelerators are calculated text that helps staff draft faster but isn't itself final document text, such as narrowing a placeholder to the options the matter's information allows. They're only as good as the information filled in on the matter, and a Word document that uses them needs one extra step before it's filed. Both are described in [Accelerators](/outlook/accelerators.md).
