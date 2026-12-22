---
title: Staff and Attorneys
summary: Every matter can name a responsible attorney and a responsible staff member as Clio users, so their details are best read from those users rather than typed into templates or copied into matter fields.
authors: [Zayn Ramdass, Claude Opus 5.5]
date: 2026-12-21
---

Every matter in Clio can name a responsible attorney and a responsible staff member, and both are Clio users whose names, email addresses, and bar numbers live on their user profiles. Typing those details into a template prints the same person on every matter, and copying them into matter custom fields means keeping two records in step. The proposal reads them from the users instead, so a template prints whoever is assigned to the matter.

## Responsible Staff

> The counts in this section were last updated December 21, 2026.

The templates name the responsible paralegal through two matter custom fields, and one template types a staff member's email address. Clio's own `Matter.ResponsibleStaff` holds the staff member assigned to a matter, along with their email address.

| Today                                          | Becomes                         | Templates | Uses |
|------------------------------------------------|---------------------------------|----------:|-----:|
| `Matter.CustomField.ResponsibleParalegal`      | `Matter.ResponsibleStaff`       | 2         | 2    |
| `Matter.CustomField.ResponsibleParalegalEmail` | `Matter.ResponsibleStaff.Email` | 3         | 3    |
| A staff member's email address, typed          | `Matter.ResponsibleStaff.Email` | 1         | 1    |

_Note: The paralegal email field has already been deleted from Clio, so the three templates that still use it print no email address today._

The four NOR letters also type a paralegal's name. The audit reports those through its check for the names of the firm's people, described in [Replaced Details](/rules/replaced-details.md), and each becomes `Matter.ResponsibleStaff.Name`.

**Retires:** `Matter.CustomField.ResponsibleParalegal`, `Matter.CustomField.ResponsibleParalegalEmail` (the latter already deleted from Clio)
**Changes:** `Matter.CustomField.ResponsibleParalegal` -> `Matter.ResponsibleStaff`; `Matter.CustomField.ResponsibleParalegalEmail` -> `Matter.ResponsibleStaff.Email`

## Responsible Attorney

> The counts in this section were last updated December 21, 2026.

An attorney's ARDC number reaches the templates three ways today: through the attorney's phone number field, through a matter custom field, and typed. Signature and prepared-by blocks in a few templates also type an attorney's name or email address.

| Today                                                         | Becomes                                | Templates | Uses |
|---------------------------------------------------------------|----------------------------------------|----------:|-----:|
| `Matter.ResponsibleAttorney.PhoneNumber`                      | `Matter.ResponsibleAttorney.BarNumber` | 76        | 77   |
| `Matter.CustomField.ResponsibleAttorneyArdc`                  | `Matter.ResponsibleAttorney.BarNumber` | 2         | 2    |
| An attorney's ARDC number, typed                              | `Matter.ResponsibleAttorney.BarNumber` | 3         | 3    |
| An attorney's name, typed in a signature or prepared-by block | `Matter.ResponsibleAttorney.Name`      | 4         | 8    |
| An attorney's email address, typed                            | `Matter.ResponsibleAttorney.Email`     | 2         | 2    |

The name, ARDC number, and email address in a block change together, so a block can't pair one attorney's name with another's number.

**Retires:** `Matter.CustomField.ResponsibleAttorneyArdc` (already deleted from Clio)
**Changes:** `Matter.ResponsibleAttorney.PhoneNumber` or `Matter.CustomField.ResponsibleAttorneyArdc` -> `Matter.ResponsibleAttorney.BarNumber`

## Bar Numbers

Clio didn't always have a place for an attorney's bar number, so the firm kept ARDC numbers in the attorneys' phone number field, and the templates print that field on the ARDC line. Clio now has a bar number field on each user profile, which makes the workaround unnecessary.

### Order of Changes

The new tag prints nothing until the bar numbers are in place, so the change happens in this order:

1. Confirm each attorney's ARDC number is in the bar number field on their Clio user profile.
2. Switch the templates to `Matter.ResponsibleAttorney.BarNumber`.
3. Replace the ARDC number in each attorney's phone number field with the firm's number and the attorney's extension.
