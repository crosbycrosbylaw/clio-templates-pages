---
title: Parties and court
---

The tags in these tables are shown without their brackets and without the leading `Matter.`: `CustomField.OpposingCounsel.Name` stands for `<< Matter.CustomField.OpposingCounsel.Name >>`.

## Opposing counsel

*Opposing Counsel* is a matter field that links to a contact, so one field provides the attorney's name, address and email address. It replaces an older field that held only a typed name.

| Today | Becomes | Templates | Uses |
| --- | --- | ---: | ---: |
| `CustomField.OpposingAttorney` | `CustomField.OpposingCounsel.Name` | 1 | 2 |

**Retired:** the matter field *Opposing Attorney*, which has already been deleted from Clio. The template that still uses it is Judgment For Adoption.

## Date of birth

Clio has a built-in date of birth for every person. The firm's account also has a contact field called *Date of Birth* that holds the same information as typed text. No template uses the typed one.

**Retired:** the contact field *Date of Birth*. The built-in date stays.

## County and judicial circuit

Two matter fields print in court captions. *Jurisdiction* holds the county and appears in 55 templates. *Judicial Circuit* appears in 60.

| Field | Today | Becomes |
| --- | --- | --- |
| *Jurisdiction* | Typed text | Dropdown list of the 102 Illinois counties |
| *Judicial Circuit* | Typed text | Dropdown list of the 24 numbered circuits and Cook County |

Both keep their names, so the templates that use them do not change. A dropdown prevents the spelling and matching errors that the [county and circuit check](../rules/matter-values.md) finds today.

Two probate templates use an older circuit field:

| Today | Becomes | Templates | Uses |
| --- | --- | ---: | ---: |
| `CustomField.CourtCircuit` | `CustomField.JudicialCircuit` | 2 | 2 |

**Retired:** the matter field *Court Circuit*, which has already been deleted from Clio.

### Counties in each circuit

The audit uses this list to check that a matter's circuit matches its county. It follows the [Illinois Courts list of chief judges](https://www.illinoiscourts.gov/courts/circuit-court/courts-circuit-court-chief-judges-and-administrative-staff/), read on December 9, 2026.

| Circuit | Counties |
| --- | --- |
| 1st | Alexander, Jackson, Johnson, Massac, Pope, Pulaski, Saline, Union, Williamson |
| 2nd | Crawford, Edwards, Franklin, Gallatin, Hamilton, Hardin, Jefferson, Lawrence, Richland, Wabash, Wayne, White |
| 3rd | Bond, Madison |
| 4th | Christian, Clay, Clinton, Effingham, Fayette, Jasper, Marion, Montgomery, Shelby |
| 5th | Clark, Coles, Cumberland, Edgar, Vermilion |
| 6th | Champaign, DeWitt, Douglas, Macon, Moultrie, Piatt |
| 7th | Greene, Jersey, Macoupin, Morgan, Sangamon, Scott |
| 8th | Adams, Brown, Calhoun, Cass, Mason, Menard, Pike, Schuyler |
| 9th | Fulton, Hancock, Henderson, Knox, McDonough, Warren |
| 10th | Marshall, Peoria, Putnam, Stark, Tazewell |
| 11th | Ford, Livingston, Logan, McLean, Woodford |
| 12th | Will |
| 13th | Bureau, Grundy, LaSalle |
| 14th | Henry, Mercer, Rock Island, Whiteside |
| 15th | Carroll, Jo Daviess, Lee, Ogle, Stephenson |
| 16th | Kane |
| 17th | Boone, Winnebago |
| 18th | DuPage |
| 19th | Lake |
| 20th | St. Clair |
| 21st | Iroquois, Kankakee |
| 22nd | McHenry |
| 23rd | DeKalb, Kendall |
| 24th | Monroe, Perry, Randolph, Washington |
| Cook County | Cook |
