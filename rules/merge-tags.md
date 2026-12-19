---
title: Merge tag problems
---

These five rules find merge tags that print nothing, print the wrong thing or rely on a field the standard retires, and the gaps that deleted tags left behind: 13 findings in 10 templates.

## Retired fields

A field can be retired without another field taking its place, because the template can work out the same information. A tag for such a field is reported here.

Today this is one field, *Number of Children*, in four templates:

| Template | Uses |
| --- | ---: |
| Petition for Dissolution of Marriage - with Children | 26 |
| Petition for Temporary Allocation of Parenting Time | 14 |
| Petition for Temporary Child Support and Maintenance | 8 |
| Petition for Temporary Sole and Exclusive Possession of the Marital Residence | 6 |

**Correction:** the template counts the children linked to the matter. See [Children](../migration/children.md#number-of-children).

## Tags Clio cannot fill

Clio can only fill a tag that is spelled correctly and names a field that exists. The audit checks every tag against the fields in the firm's Clio account.

| Template | Tag | Problem |
| --- | --- | --- |
| 30 Day Summons | `Matter.CustomField.Petitioner,Name` | A comma where a period belongs |
| Acceptance of Service Template | `Matter.CustomField.Petitioner,Name` | A comma where a period belongs |
| Probate - Petition For Temporary and Plenary Guardianship | `Matter.CustomField.OurClientCountyOfResidence` | The field was deleted from Clio |
| Probate - Petition For Temporary and Plenary Guardianship | `Matter.CustomField.RespondentCountyOfResidence` | No such field exists |

**Correction:** the first two become `<< Matter.CustomField.Petitioner.Name >>`. For the last two, the audit reports the problem but does not name a replacement.

## Incomplete contact tags

Some fields hold a whole contact rather than a single piece of text. A tag for one has to say which detail to print: `<< Matter.CustomField.Petitioner.Name >>` prints a name, while `<< Matter.CustomField.Petitioner >>` prints nothing.

No template has this problem today.

## Unclosed tags

A tag needs both pairs of brackets. If one is missing, Clio does not recognize the tag and prints it exactly as typed.

One template has this problem: Letter to Client regarding Retainer Replenishment, where `<< Firm.Email` has no closing brackets.

**Correction:** close the tag. In this letter the tag sits in the old contact details at the top of the page, which the [current letterhead](letterhead.md) replaces.

## Empty slots

When a tag or a typed value is deleted and nothing takes its place, the sentence keeps the gap. The audit looks for the two marks such a gap leaves in plain text: a comma followed by another comma, as in `the Petitioner, , by and through`, and two spaces where a name was, as in `Sheriff of  County`.

| Template | Where | Uses |
| --- | --- | ---: |
| Notice of Parentage | The sheriff's county | 2 |
| Petition to Appoint GAL | The petitioner's name, in three places, and the caption's circuit | 4 |

**Correction:** in the Petition to Appoint GAL, the tags and the caption every other pleading uses. In the Notice of Parentage, the county where the person served lives.
