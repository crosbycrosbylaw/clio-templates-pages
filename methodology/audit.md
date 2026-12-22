---
title: Audit
summary: The audit engine compares every template with the template standard and lists each difference as a finding, so the state of the whole library can be measured at any time instead of rediscovered one template at a time.
authors: [Zayn Ramdass, Claude Opus 5.5]
date: 2026-12-21
---

The audit is a read-only check of the firm's Word templates in Clio. It compares each one with the template standard and lists everything that doesn't meet it. It never changes a template or a matter, so it can be run as often as needed.

## Terms

| Term            | Meaning |
|-----------------|---------|
| Template        | A Word document stored in Clio that Clio fills in to produce a finished document |
| Merge tag       | Text between double angle brackets, such as `<< Firm.Name >>`, which Clio replaces with information from the matter |
| Field           | The place in Clio where a piece of information is kept, such as *Judicial Circuit* on a matter |
| Placeholder     | Text left for staff to complete by hand, such as `[his|her]` |
| Rule            | One check the audit makes, such as the check for typed dates |
| Finding         | One difference between a template and the standard, found by one rule |
| Allowed finding | A finding the firm lets stand, for a recorded reason |

## Findings

> Counts in this section were last updated December 21, 2026.

The audit reads 97 templates and reports 2,376 findings in 96 of them. A finding names the template, shows what was found and, for most rules, states what should be there instead. One finding can cover several uses of the same text in the same template.

The one template with no findings is BLANK Letter, which holds the current letterhead and serves as the reference for the [Letterhead](/rules/letterhead.md) rule.

The rules are grouped by what they look for, and each group has its own page; [Rules](/rules/index.md) lists them with their counts. A separate check, described in [Matter Values](/rules/matter-values.md), covers the information on the matters themselves rather than the templates.

The audit checks the cleanup and the standard. It has no checks for accelerators, which are described in [Outlook](/outlook/index.md).

## Allowances

> Counts in this section were last updated December 21, 2026.

Some findings are right as they are. The firm lets one stand by recording it with a reason, and the audit then leaves it out of the count. If a recorded finding stops matching anything, for example because the template changed, the audit reports that instead, so the list can't go out of date. A rule can also be left out of the audit as a whole.

51 findings stand today:

| Reason                                                                         | Where                                                                           | Findings |
|--------------------------------------------------------------------------------|---------------------------------------------------------------------------------|---------:|
| Red text draws the client's attention to the terms the agreement binds them to | The Divorce, Family, Guardianship, Probate, and Real Estate retainer agreements | 35       |
| Headings and text of a statutory form, in the form's own size                  | POA Healthcare and POA for Property                                             | 7        |
| Prescribed statutory text                                                      | Pronouns in the Notice of Parentage and the Small Estate Affidavit              | 4        |
| Statutory text of the Illinois power of attorney form                          | Two dates in POA for Property                                                   | 2        |
| Set large on purpose: the cover sheet asks for urgent handling                 | Medical Records Request Fax Cover and Letter                                    | 2        |
| The relocation statute's own list of counties                                  | Parenting Plan (With Chart)                                                     | 1        |
| **Total**                                                                      |                                                                                 | **51**   |

## Limits

The audit checks text, tags, fonts, pictures, and settings. It doesn't judge legal content or page layout; those need a person to review them.

It doesn't read checkboxes. Where the matter's information settles the answer, a checkbox can be ticked in advance, but checkboxes are only ever partly pre-filled: staff always review and complete them.

It covers Word templates only, not the PDF forms the firm fills in.

## Completion

Corrections are made to a separate copy of the templates, and the audit is then run on that copy. The set is complete when the audit reports no findings other than those the firm has chosen to allow. The templates in Clio don't change until then.
