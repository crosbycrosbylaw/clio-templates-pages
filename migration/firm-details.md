---
title: Firm details
---

The firm's details are typed into almost every template today. Clio already keeps each one in the firm's account, so the templates use those fields instead. When a detail changes, it is updated once in Clio and every document generated afterwards is correct.

## Replacements

| Detail | Typed today as | Becomes | Templates | Uses |
| --- | --- | --- | ---: | ---: |
| Name | `Crosby & Crosby LLP`, with or without a comma, often in capitals | `<< Firm.Name >>` | 93 | 200 |
| Address | 11 different spellings | `<< Firm.Address >>` | 96 | 114 |
| Phone | `(815) 367-6432` or `815-367-6432` | `<< Firm.Phone >>` | 85 | 91 |
| Email | The firm's e-service address, once with `www.` in front | `<< Firm.Email >>` | 75 | 78 |
| Website | `www.crosbyandcrosbylaw.com` | `<< Firm.Website >>` | 23 | 23 |
| Fax | `(217) 336-2403` | `<< Firm.FaxNumber >>` | 0 | 0 |

No template types the fax number today. The entry is there so that the audit catches it if one does.

## What each tag prints

These are the values in Clio, as printed on a document generated for the firm's test matter.

| Tag | Prints |
| --- | --- |
| `<< Firm.Name >>` | Crosby & Crosby PC |
| `<< Firm.Address >>` | 3815 N. Mulford Rd. #4<br>Rockford, Illinois 61114 |
| `<< Firm.Phone >>` | (815) 367-6432 |
| `<< Firm.Email >>` | The firm's e-service address |
| `<< Firm.Website >>` | `https://www.crosbyandcrosbylaw.com/` |
| `<< Firm.FaxNumber >>` | (217) 336-2403 |

## Visible differences

- **The firm's name changes from LLP to PC.** Every typed use says LLP. Clio holds PC.
- **The name is no longer in capitals.** Where a template types it in capitals, the tag prints it as Clio holds it.
- **The address reads the same everywhere.** Today the suite is written as `#4`, `Suite 4` or `Ste. 4`, or left out, and one template has the wrong ZIP code.
- **The website includes `https://`.**

Typed details inside an old letterhead are removed with it rather than replaced one at a time. See [Letterhead](../rules/letterhead.md).
