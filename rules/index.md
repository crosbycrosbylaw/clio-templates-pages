---
title: Rules
summary: The audit's 33 rules are grouped by what they look for, and each group has a page that says what the rules compare, why it matters, where things stand, and how each finding is corrected.
authors: [Zayn Ramdass, Claude Opus 5.5]
date: 2026-12-21
---

Each rule is one check the audit makes, and each page covers a group of related rules. How the audit runs, and how the firm lets a finding stand, is described in [Audit](/methodology/audit.md).

## Groups

> Counts in this section were last updated December 21, 2026.

One finding can cover several uses of the same text in the same template. Allowed findings are counted apart from the others.

| Page                                             | What the audit looks for                                                                             | Rules  | Templates | Findings  | Allowed |
|--------------------------------------------------|------------------------------------------------------------------------------------------------------|-------:|----------:|----------:|--------:|
| [Replaced Details](/rules/replaced-details.md)   | Firm, staff or attorney details typed as plain text, and tags for fields the standard replaces       | 3      | 96        | 680       | 0       |
| [Merge Tags](/rules/merge-tags.md)               | Tags that print nothing or the wrong thing, tags for retired fields, and gaps that deleted tags left | 5      | 10        | 13        | 0       |
| [Placeholders](/rules/placeholders.md)           | Placeholders and instructions to staff written in a form other than the standard's                   | 2      | 92        | 1,107     | 0       |
| [Dates](/rules/dates.md)                         | Dates typed as text, and dates printed in a format other than the firm's                             | 4      | 32        | 50        | 2       |
| [Typed Values](/rules/typed-values.md)           | Counties, notary venues, pronouns, page totals, and links typed into the template                    | 5      | 68        | 139       | 5       |
| [Formatting](/rules/formatting.md)               | Text in a font or size other than Times New Roman 12, coloured text and struck-through text          | 4      | 48        | 299       | 44      |
| [Wording](/rules/wording.md)                     | Words the dictionary doesn't know, and wording about minor children that counts every child          | 2      | 34        | 58        | 0       |
| [Calculated Fields](/rules/calculated-fields.md) | Word calculations that Word isn't told to update, fields that ask for text, and field formats        | 7      | 2         | 2         | 0       |
| [Letterhead](/rules/letterhead.md)               | Any letterhead other than the current one                                                            | 1      | 27        | 28        | 0       |
| **Total**                                        |                                                                                                      | **33** | **96**    | **2,376** | **51**  |

The information on the matters themselves is checked separately; see [Matter Values](/rules/matter-values.md).
