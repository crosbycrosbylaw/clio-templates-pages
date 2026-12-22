---
title: Merge Tags
summary: A merge tag that's misspelled, unclosed, or bound to a retired field prints nothing or the wrong thing, so these rules find each one, along with the gaps that deleted tags left behind.
authors: [Zayn Ramdass, Claude Opus 5.5]
date: 2026-12-21
---

> Counts on this page were last updated December 21, 2026.

These five rules find merge tags that print nothing, print the wrong thing or rely on a field the standard retires, and the gaps that deleted tags left behind: 13 findings in 10 templates.

## Retired Fields

### Rule

A field can be retired without another field taking its place, because the template can work out the same information. A tag for such a field is reported here.

### Standing

Today this is one field, *Number of Children*, in four templates:

| Template                                                                      | Uses |
|-------------------------------------------------------------------------------|-----:|
| Petition for Dissolution of Marriage - with Children                          | 26   |
| Petition for Temporary Allocation of Parenting Time                           | 14   |
| Petition for Temporary Child Support and Maintenance                          | 8    |
| Petition for Temporary Sole and Exclusive Possession of the Marital Residence | 6    |

### Remediation

The template counts the children linked to the matter. See [Number of Children](/migration/children.md#number_of_children).

## Tags Clio Can't Fill

### Rule

Clio can only fill a tag that's spelled correctly and names a field that exists. The audit checks every tag against the fields in the firm's Clio account.

### Standing

| Template                                                  | Tag                                              | Problem |
|-----------------------------------------------------------|--------------------------------------------------|---------|
| 30 Day Summons                                            | `Matter.CustomField.Petitioner,Name`             | A comma where a period belongs |
| Acceptance of Service Template                            | `Matter.CustomField.Petitioner,Name`             | A comma where a period belongs |
| Probate - Petition For Temporary and Plenary Guardianship | `Matter.CustomField.OurClientCountyOfResidence`  | The field was deleted from Clio |
| Probate - Petition For Temporary and Plenary Guardianship | `Matter.CustomField.RespondentCountyOfResidence` | No such field exists |

### Remediation

The first two become `<< Matter.CustomField.Petitioner.Name >>`. For the last two, the audit reports the problem but doesn't name a replacement.

## Incomplete Contact Tags

### Rule

Some fields hold a whole contact rather than a single piece of text. A tag for one has to say which detail to print: `<< Matter.CustomField.Petitioner.Name >>` prints a name, while `<< Matter.CustomField.Petitioner >>` prints nothing.

### Standing

No template has this problem today.

## Unclosed Tags

### Rule

A tag needs both pairs of brackets. If one is missing, Clio doesn't recognize the tag and prints it exactly as typed.

### Standing

One template has this problem: Letter to Client regarding Retainer Replenishment, where `<< Firm.Email` has no closing brackets.

### Remediation

Close the tag. In this letter the tag sits in the old contact details at the top of the page, which the [current letterhead](/rules/letterhead.md) replaces.

## Empty Slots

### Rule

When a tag or a typed value is deleted and nothing takes its place, the sentence keeps the gap. The audit looks for the two marks such a gap leaves in plain text: a comma followed by another comma, as in `the Petitioner, , by and through`, and two spaces where a name was, as in `Sheriff of  County`.

### Standing

| Template                | Where                                                             | Uses |
|-------------------------|-------------------------------------------------------------------|-----:|
| Notice of Parentage     | The sheriff's county                                              | 2    |
| Petition to Appoint GAL | The petitioner's name, in three places, and the caption's circuit | 4    |

### Remediation

In the Petition to Appoint GAL, the tags and the caption every other pleading uses. In the Notice of Parentage, the county where the person served lives.
