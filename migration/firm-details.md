---
title: Firm Details
summary: One of the largest concerns addressed by the audit is fixed text being used for firm details in templates, since Clio reserves global `Firm.<x>` merge tags for this purpose.
authors: [Zayn Ramdass, Claude Opus 5.5]
date: 2026-12-21
---

Template maintainability is a priority when curating a library, and using static text for dynamic values, such as firm details, is one of the quickest ways to diminish it. While previously generated documents can't be amended automatically, using merge tags for these details ensures that future changes are automatically reflected against the entire store.

## Measurement

> The values in this section were last updated December 21, 2026.

These are the values in Clio, as printed on a document generated for the firm's test matter.
This is useful to demonstrate that the adoption of the `Firm.<x>` merge tags is already functional, and that consistency in render format is a beneficial side-effect.

| Detail        | Tag                    | Value |
|---------------|------------------------|-------|
| Name          | `<< Firm.Name >>`      | Crosby & Crosby PC |
| Address       | `<< Firm.Address >>`   | 3815 N. Mulford Rd. #4<br>Rockford, Illinois 61114 |
| Phone Number  | `<< Firm.Phone >>`     | (815) 367-6432 |
| Email Address | `<< Firm.Email >>`     | <eservice@crosbyandcrosbylaw.com> |
| Website       | `<< Firm.Website >>`   | `https://www.crosbyandcrosbylaw.com/` |
| Fax Number    | `<< Firm.FaxNumber >>` | (217) 336-2403 |

## Mechanism

> The counts used in this table were last updated December 21, 2026.

The way that static text is found uses string comparison from entries in a configuration file.
The `Matches` column in the table below describes the specific comparison for each detail in layman's terms.

| Detail        | Matches                                                                  | Templates | Uses |
|---------------|--------------------------------------------------------------------------|-----------|-----:|
| Name          | `Crosby & Crosby LLP`, with or without a comma, often in capitals        | 93        | 200  |
| Address       | 11 different spellings                                                   | 96        | 114  |
| Phone Number  | `(815) 367-6432`, `815-367-6432`                                         | 85        | 91   |
| Email Address | `eservice@crosbyandcrosbylaw.com`, `www.eservice@crosbyandcrosbylaw.com` | 75        | 78   |
| Website       | `www.crosbyandcrosbylaw.com`                                             | 23        | 23   |
| Fax           | `(217) 336-2403`                                                         | 0         | 0    |

_Note: No template types the fax number today. The entry is there so that the audit catches it if one does._

## Changes

Below documents what would change in existing templates should the proposal be accepted.

- **LLP -> PC** - Changed templates have "LLP" replaced with "PC"
- **Capitalization** - Changed templates have details rendered with consistent casing
- **Address** - Changed templates with the firm address would have consistent format
- **Website Protocol** - Changed templates with the firm website would include the HTTPS scheme (`https://`)

## Exclusions

Certain instances of fixed template text reside inside letterheads, which are excluded from the relevant audit rules. They're instead governed by their own rule described in [Letterhead](/rules/letterhead.md).
