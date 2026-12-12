---
title: How the audit works
---

The audit is a read-only check of the firm's 97 Word templates in Clio. It compares each one with the template standard and lists everything that does not meet it. It never changes a template or a matter.

Each item on the list is a **finding**. A finding names the template, shows what was found and, for most rules, states what should be there instead.

## Terms used on these pages

| Term | Meaning |
| --- | --- |
| Template | A Word document stored in Clio that Clio fills in to produce a finished document |
| Merge tag | Text between double angle brackets, such as `<< Firm.Name >>`, which Clio replaces with information from the matter |
| Field | The place in Clio where a piece of information is kept, such as *Judicial Circuit* on a matter |
| Placeholder | Text left for staff to complete by hand, such as `Petitioner/Respondent` |

## The rules

Counts are from the audit of December 11, 2026. One finding can cover several uses of the same text in the same template.

| Rule | What the audit looks for | Templates | Findings |
| --- | --- | ---: | ---: |
| [Typed and replaced details](replaced-details.md) | Firm, staff or attorney details typed as plain text, and tags for fields the standard replaces | 96 | 676 |
| [Near misses](replaced-details.md#near-misses) | Misspelled versions of those typed details | 0 | 0 |
| [Retired fields](merge-tags.md#retired-fields) | Tags for fields the standard retires without a direct replacement | 4 | 4 |
| [Tags Clio cannot fill](merge-tags.md#tags-clio-cannot-fill) | Misspelled tags, and tags for fields that do not exist | 3 | 4 |
| [Incomplete contact tags](merge-tags.md#incomplete-contact-tags) | Tags that name a contact but not which detail to print | 0 | 0 |
| [Unclosed tags](merge-tags.md#unclosed-tags) | Tags missing their opening or closing brackets | 1 | 1 |
| [Placeholders](placeholders.md) | Choices and blanks left for staff to complete | 81 | 306 |
| [Calculated fields](calculated-fields.md) | Templates with Word calculations that do not tell Word to update them | 1 | 1 |
| [Letterhead](letterhead.md) | Any letterhead other than the current one | 27 | 28 |
| **Total** | | | **1,020** |

A separate check covers information on the matters themselves: whether each [county and judicial circuit](matter-values.md) is valid and whether the two agree.

## What the audit does not cover

The audit checks text, tags, pictures and settings. It does not judge legal content, wording or page layout; those need a person to review them. It covers Word templates only, not the firm's fillable PDF forms.

## When the work is complete

Corrections are made to a separate copy of the templates, and the audit is then run on that copy. The set is complete when the audit reports no findings other than those the firm has chosen to allow. The templates in Clio stay as they are until then.
