---
title: County and judicial circuit
---

The other rules check templates. This one checks the information on matters, because a correct template still prints a wrong caption if the matter holds a wrong county or circuit.

## What the audit looks for

Two matter fields print in court captions: *Jurisdiction*, which holds the county, and *Judicial Circuit*. Each Illinois county belongs to one circuit, so the audit can check both fields and whether they agree.

| Check | What it means | Findings |
| --- | --- | ---: |
| Circuit missing | The county is filled in, but the circuit is blank | 12 |
| Not on the list | The value is not an Illinois county or circuit | 6 |
| Spelling | The value is right, but its capitalization is not | 2 |
| Circuit wrong | The circuit is not the one the county belongs to | 1 |
| Circuit without a county | The circuit is filled in, but the county is blank | 0 |
| **Total** | | **21** |

The check was last run on December 9, 2026, over all 773 matters. The 21 findings are on 17 matters, one of which is the firm's test matter.

## Why it matters

Both fields are typed by hand today, so a slip prints in the caption as typed. One template, Notice of Motion, also uses the county to choose the courthouse city.

## What the correction looks like

Where the county is valid, the audit names the circuit that belongs to it. Where a value is not on the list, someone has to choose the right one.

Changing both fields to dropdown lists prevents new errors of this kind. See [Parties and court](../migration/parties-and-court.md#county-and-judicial-circuit), which also lists the counties in each circuit.
