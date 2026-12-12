---
title: Children
---

Today a matter holds each child's details in separate fields: one for the name, one for the date of birth, and so on, for up to six children. Under the standard, each child is a contact linked to the matter. Their details are entered once, on the contact, and every template reads them from there.

The six fields that hold the links, *Child 1* through *Child 6*, already exist in Clio.

## Replacements

Every tag in this table begins with `Matter.CustomField.`, which is left out to save space. `Child#.Name` stands for `<< Matter.CustomField.Child1.Name >>` and so on through Child 6.

| Detail | Today | Becomes | Templates | Uses |
| --- | --- | --- | ---: | ---: |
| Name | `Child#Name` | `Child#.Name` | 5 | 24 |
| Initials | `Child#Initials` | `Child#.CustomField.Initials` | 12 | 181 |
| Date of birth, written out | `Child#Dob.Verbose` | `Child#.DateOfBirth.Verbose` | 13 | 188 |
| Date of birth, in numbers | `Child#Dob` | `Child#.DateOfBirth` | 2 | 6 |
| Sex | `Child#Sex` | `Child#.CustomField.Sex` | 1 | 5 |

In total, 17 templates use these fields.

## Retired fields

| Matter field | Replaced by |
| --- | --- |
| *Child # - Name*, *Child # - DoB*, *Child # - Initials*, *Child # - Sex* | The same details on the linked contact |
| *Child # - Age* | The age, worked out from the contact's date of birth |
| *Minor Child #* | *Child #*, which links adults and minors alike |
| *Number of Children* | A count of the children linked to the matter |
| *Children* (checkbox) | Nothing. A linked child already shows that the matter has children |

No template uses the *Child # - Age*, *Minor Child #* or *Children* fields today.

## Number of children

The template counts the linked children instead of relying on a number typed on the matter. The count, the list and the choice between "child" and "children" therefore always agree.

This affects the four templates that use *Number of Children*, listed under [Retired fields](../rules/merge-tags.md#retired-fields).

## Ages

The template works out each age from the child's date of birth on the day the document is generated or opened in Word, so nobody has to update it after a birthday.

## Minor children

*Child 1* through *Child 6* can include adult children. Where a template speaks of **minor** children, it counts and lists only those under 18. Where it speaks of all the children born to the parties, it includes everyone.

| On the matter | What the document shows |
| --- | --- |
| One or more children under 18 | The number and list of minors, with "child" or "children" to match |
| A child with no date of birth | The child counts as a minor. `DATE OF BIRTH` appears in place of the date, and the wording about minor children is highlighted for staff to check |
| Only adult children, or none | The placeholders stay in place, highlighted, because a document about minors needs information the matter does not have |

In a table or a list with one child per line, adults are left out without leaving a gap.

For example, a matter with an adult child and two children under 18 would print:

> The parties have two (2) minor children, namely B.B., born March 4, 2015; and F.F., born July 9, 2018.

### Where the minors-only wording applies

- Judgment of Dissolution of Marriage
- Letter to Guardian ad Litem regarding Appointment to Case
- Marital Settlement Agreement - with Children, in its Minor Children section
- Motion
- Motion for Finding of Abuse of Allocated Parenting Time
- Parenting Plan, whose table of children also gains a sixth line
- Petition For Temporary and Permanent Relief
- Petition For Temporary and Permanent Relief - Job Search
- Petition for Temporary Allocation of Parenting Time
- Petition for Temporary Child Support and Maintenance
- Petition for Temporary Sole and Exclusive Possession of the Marital Residence

The Petition for Dissolution of Marriage - with Children uses both. It lists every child born to the parties, and its later references to the minor children follow the number of minors.

## How this was tested

Test templates with these calculations were generated on the firm's test matter. The results were correct both in Clio's PDF and in Word after its fields were updated. The minor-children test used sample children typed into the template, because the test matter has only an adult child.

These calculations depend on Word updating its fields when a document opens. See [Calculated fields](../rules/calculated-fields.md).
