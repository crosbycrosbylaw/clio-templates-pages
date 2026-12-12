---
title: Staff and attorneys
---

Every matter in Clio can name a responsible attorney and a responsible staff member. Both are Clio users, so their names, email addresses and bar numbers are kept on their user profiles. The templates read them from there instead of from typed text or separate matter fields.

The tags in these tables are shown without their brackets and without the leading `Matter.`: `ResponsibleStaff.Email` stands for `<< Matter.ResponsibleStaff.Email >>`.

## Responsible staff

| Today | Becomes | Templates | Uses |
| --- | --- | ---: | ---: |
| `CustomField.ResponsibleParalegal` | `ResponsibleStaff` | 2 | 2 |
| `CustomField.ResponsibleParalegalEmail` | `ResponsibleStaff.Email` | 3 | 3 |
| A staff member's email address, typed | `ResponsibleStaff.Email` | 1 | 1 |

**Retired:** the matter fields *Responsible Paralegal* and *Responsible Paralegal Email*. The email field has already been deleted from Clio, so the three templates that still use it have no email address to print.

## Responsible attorney

| Today | Becomes | Templates | Uses |
| --- | --- | ---: | ---: |
| `ResponsibleAttorney.PhoneNumber` | `ResponsibleAttorney.BarNumber` | 76 | 77 |
| `CustomField.ResponsibleAttorneyArdc` | `ResponsibleAttorney.BarNumber` | 2 | 2 |
| An attorney's ARDC number, typed | `ResponsibleAttorney.BarNumber` | 3 | 3 |
| An attorney's name, typed in a signature or prepared-by block | `ResponsibleAttorney.Name` | 4 | 8 |
| An attorney's email address, typed | `ResponsibleAttorney.Email` | 2 | 2 |

**Retired:** the matter field *Responsible Attorney ARDC*, which has already been deleted from Clio.

The name, ARDC number and email address in a block change together. That way a block cannot pair one attorney's name with another's number.

## Why the phone number tag prints an ARDC number

Clio did not always have a place for an attorney's bar number, so the firm kept ARDC numbers in the attorneys' phone number field, and the templates print that field on the ARDC line. Clio now has a bar number field, which makes the workaround unnecessary.

The change happens in this order, because the new tag prints nothing until the bar numbers are in place:

1. Enter each attorney's ARDC number in the bar number field on their Clio user profile.
2. Switch the templates to `<< Matter.ResponsibleAttorney.BarNumber >>`.
3. Replace the ARDC number in each attorney's phone number field with the firm's number and the attorney's extension.
