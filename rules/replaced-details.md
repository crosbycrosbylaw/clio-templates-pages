---
title: Replaced Details
summary: Firm, staff, and attorney details typed into a template print the same on every matter and go stale when the details change, so these rules find each one and name the merge tag that replaces it.
authors: [Zayn Ramdass, Claude Opus 5.5]
date: 2026-12-21
---

> Counts on this page were last updated December 21, 2026.

These rules find information that a template should take from Clio but doesn't, or takes from the wrong place: 680 findings in 96 of the 97 templates. The exception is BLANK Letter, which was updated on December 11, 2026.

## Details and Fields

### Rule

**Typed details.** The firm's name, address, phone number, email address or website, or an attorney's or staff member's details, typed as plain text. The audit recognizes each spelling the templates use today, in upper or lower case, including an address split over two lines.

**Replaced fields.** A merge tag for a field that the standard replaces with a better one, such as a text field for a child's name that a linked contact now provides.

The attorneys' names in the letterhead, above the title *Partner* or *Attorney*, are part of the letterhead and stay as typed. The [Letterhead](/rules/letterhead.md) rule covers them.

### Importance

Typed text doesn't change when the information does. If the firm's suite number changes, every template that types the address has to be found and edited by hand. A template that uses `<< Firm.Address >>` prints the new address as soon as Clio is updated.

Typed names carry a further risk. A signature block that types one attorney's name prints that name on another attorney's matter.

### Standing

676 findings in 96 templates.

### Remediation

| Before                                                   | After |
|----------------------------------------------------------|-------|
| `(815) 367-6432`                                         | `<< Firm.Phone >>` |
| `3815 N Mulford Road, Suite 4, Rockford, Illinois 61114` | `<< Firm.Address >>` |
| `<< Matter.CustomField.Child1Initials >>`                | `<< Matter.CustomField.Child1.CustomField.Initials >>` |

Every finding under this rule names the exact tag to use. The full list of replacements, with how often each occurs, is in the migration pages:

- [Firm Details](/migration/firm-details.md)
- [Staff and Attorneys](/migration/staff-and-attorneys.md)
- [Parties and Court](/migration/parties-and-court.md)
- [Children](/migration/children.md)

## Names of the Firm's People

### Rule

The rule above recognizes the attorneys' names and bar numbers and the firm's email addresses. This rule looks for the names of the firm's other people typed as plain text, such as a paralegal named in a letter. It reads the names from a list the firm keeps; if the list is missing, the audit says so and doesn't report the templates as clean.

### Standing

4 findings, one in each of the four NOR letters: NOR Our Client Auto Ins, NOR Our Client Medical Ins, NOR Them Auto Ins and PI Ins NOR.

### Remediation

`<< Matter.ResponsibleStaff.Name >>`, which prints whoever is responsible for the matter.

## Near Misses

### Rule

A typing error can hide a detail from the first rule. The audit therefore also looks for close misspellings of the firm's name, street, phone number, website and email addresses, and reports any that the known spellings don't cover.

### Standing

None today. The check stays in place to catch new ones.
