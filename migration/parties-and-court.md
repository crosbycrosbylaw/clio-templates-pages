---
title: Parties and Court
summary: Custom fields allocated for case party details and court information can be optimized using a different field type or derived from adjacent information, making their current fields obsolete.
authors: [Zayn Ramdass, Claude Opus 5.5]
date: 2026-12-21
---

## Opposing Counsel

Opposing counsel is an entity, so its information is best held and accessed as a contact.
The proposal replaces the open-text `Matter.CustomField.OpposingAttorney` with the `.Name` expansion from the `Matter.CustomField.OpposingCounsel` contact field.

**Retires:** `Matter.CustomField.OpposingAttorney` (already deleted from Clio)
**Changes:** `Matter.CustomField.OpposingAttorney` -> `Matter.CustomField.OpposingCounsel.Name`

## Date of Birth

Dates of birth belong to people, so they're most appropriately accessed as properties of a contact.
The proposal replaces the open text `[Contact].CustomField.DateOfBirth` with the native `[Contact].DateOfBirth`, which is typed and thus supports Clio's built-in datetime expansions (e.g. `.Verbose`).

**Retires:** `[Contact].CustomField.DateOfBirth`
**Changes:** `[Contact].CustomField.DateOfBirth` -> `[Contact].DateOfBirth` or `[Contact].DateOfBirth.Verbose`

## County and Judicial Circuit

Court captions require the county that has jurisdiction over the case, as well as the circuit number that the jurisdiction falls under. Since legal practices are bounded by state lines, there are finite sets available for both of these values.
The proposal replaces the open text `Matter.CustomField.Jurisdiction` with a new custom field (with the same name) re-typed as a dropdown list of the 102 IL counties. The `Matter.CustomField.JudicialCircuit` follows suit, replacing the open text field with a dropdown list of the 24 IL circuits (and Cook County, a special case).

> Both keep their names, so no fields are retired and no template changes are necessary beyond cleaning up usage of the already-deleted `Matter.CustomField.CourtCircuit`.

**Retires:** `Matter.CustomField.CourtCircuit` (already deleted from Clio)
**Changes:** `Matter.CustomField.CourtCircuit` -> `Matter.CustomField.JudicialCircuit`

### Lookup

> The lookup table was last synced with the referenced courts list on December 9, 2026.

In order to have the audit verify that matter counties match the expected circuit numbers, a registry was created to make the resolution reproducible.
The lookup table follows the list from the [Illinois Courts](https://www.illinoiscourts.gov/courts/circuit-court/courts-circuit-court-chief-judges-and-administrative-staff/) webpage.

| Circuit       | Counties |
|---------------|----------|
| First         | Alexander, Jackson, Johnson, Massac, Pope, Pulaski, Saline, Union, Williamson |
| Second        | Crawford, Edwards, Franklin, Gallatin, Hamilton, Hardin, Jefferson, Lawrence, Richland, Wabash, Wayne, White |
| Third         | Bond, Madison |
| Fourth        | Christian, Clay, Clinton, Effingham, Fayette, Jasper, Marion, Montgomery, Shelby |
| Fifth         | Clark, Coles, Cumberland, Edgar, Vermilion |
| Sixth         | Champaign, DeWitt, Douglas, Macon, Moultrie, Piatt |
| Seventh       | Greene, Jersey, Macoupin, Morgan, Sangamon, Scott |
| Eighth        | Adams, Brown, Calhoun, Cass, Mason, Menard, Pike, Schuyler |
| Ninth         | Fulton, Hancock, Henderson, Knox, McDonough, Warren |
| Tenth         | Marshall, Peoria, Putnam, Stark, Tazewell |
| Eleventh      | Ford, Livingston, Logan, McLean, Woodford |
| Twelfth       | Will     |
| Thirteenth    | Bureau, Grundy, LaSalle |
| Fourteenth    | Henry, Mercer, Rock Island, Whiteside |
| Fifteenth     | Carroll, Jo Daviess, Lee, Ogle, Stephenson |
| Sixteenth     | Kane     |
| Seventeenth   | Boone, Winnebago |
| Eighteenth    | DuPage   |
| Nineteenth    | Lake     |
| Twentieth     | St. Clair |
| Twenty-first  | Iroquois, Kankakee |
| Twenty-second | McHenry  |
| Twenty-third  | DeKalb, Kendall |
| Twenty-fourth | Monroe, Perry, Randolph, Washington |
| Cook County   | Cook     |
