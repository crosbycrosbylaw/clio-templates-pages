---
title: Matter Values
summary: A correct template still prints a wrong caption if the matter holds a wrong county or circuit, so this check reads the matters themselves and tests whether each county and circuit is valid and whether the two agree.
authors: [Zayn Ramdass, Claude Opus 5.5]
date: 2026-12-21
---

> Counts on this page were last updated December 21, 2026.

The other rules check templates. This one checks the information on matters, because a correct template still prints a wrong caption if the matter holds a wrong county or circuit.

## County and Judicial Circuit

### Rule

Two matter fields print in court captions: *Jurisdiction*, which holds the county, and *Judicial Circuit*. Each Illinois county belongs to one circuit, so the audit can check both fields and whether they agree.

### Importance

Both fields are typed by hand today, so a slip prints in the caption as typed. One template, Notice of Motion, also uses the county to choose the courthouse city.

### Standing

The check reads all 776 matters. Its 20 findings are on 16 matters, one of which is the firm's test matter.

| Check                    | What it means                                     | Findings |
|--------------------------|---------------------------------------------------|---------:|
| Circuit missing          | The county is filled in, but the circuit is blank | 11       |
| Not on the list          | The value isn't an Illinois county or circuit     | 6        |
| Spelling                 | The value is right, but its capitalization isn't  | 2        |
| Circuit wrong            | The circuit isn't the one the county belongs to   | 1        |
| Circuit without a county | The circuit is filled in, but the county is blank | 0        |
| **Total**                |                                                   | **20**   |

### Remediation

Where the county is valid, the audit names the circuit that belongs to it. Where a value isn't on the list, someone has to choose the right one.

Changing both fields to dropdown lists prevents new errors of this kind. See [County and Judicial Circuit](/migration/parties-and-court.md#county_and_judicial_circuit), which also lists the counties in each circuit.
