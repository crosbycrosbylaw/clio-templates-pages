---
title: Typed Values
summary: Counties, venues, pronouns, page totals, and links typed into a template print the same in every document, so these rules find each one and say whether it comes from the matter or is checked by staff.
authors: [Zayn Ramdass, Claude Opus 5.5]
date: 2026-12-21
---

> Counts on this page were last updated December 21, 2026.

These rules find values typed into a template that print the same in every document, where they should come from the matter or be checked by staff: 139 findings in 68 templates, and 5 more that the firm lets stand.

## Counties

### Rule

The audit reports any county typed as plain text, as *Winnebago County* or *County of Winnebago*. A highlighted county is left to the [Placeholders](/rules/placeholders.md) rule, and a county in a notary venue to the rule below.

### Importance

A county typed as text prints the same county on every matter.

### Standing

6 findings in 6 templates, all of them Winnebago. One more, *Will County* in Parenting Plan (With Chart), stands, because it's part of the relocation statute's own list of counties.

### Remediation

- Where the county is a fact of the case, as in the Small Estate Affidavit: the `[COUNTY]` placeholder.
- Where it's the firm's own county, as in the mileage clause of five retainer agreements: the county stays, highlighted violet for staff to check.

## Notary Venues

### Rule

A venue, such as `STATE OF ILLINOIS ) ss. COUNTY OF WINNEBAGO )`, names the county where a document is signed. Signing most often happens at the office, so the standard types the firm's county and highlights it violet: staff check it, then remove the highlight. The audit reports every venue not in this form.

### Standing

28 findings in 28 templates. In 22 of them the venue prints the matter's county instead, which is no surer a guess than the firm's.

### Remediation

The firm's county, typed and highlighted violet. Venues above a section 1-109 certification are corrected the same way; see [Venues on Certifications](/outlook/recommendations.md#venues_on_certifications).

## Pronouns

### Rule

The audit reports each *he*, *she*, *his* or *her* typed as plain text.

### Importance

A typed pronoun prints the same for every party.

### Standing

67 findings in 42 templates. Four more stand as prescribed statutory text, in the Notice of Parentage and the Small Estate Affidavit.

### Remediation

An option placeholder, such as `[his|her]`.

## Page Totals

### Rule

The audit reports a page total typed as text: the *of 2* in *Page 1 of 2*.

### Importance

The page number is a field, but the total stays as typed when a document grows or shrinks.

### Standing

Nine templates: Acknowledgment and Waiver of Potential Conflict of Interest, Estate Planning - Law Firm Retainer Agreement, HIPAA Release Form, Minor's Nomination for Guardianship, POA Healthcare, POA for Property, Parental Consent to Guardianship of a Minor, Parenting Plan (With Chart) and Petition for Guardianship of Minor Child.

### Remediation

Word's page count field.

## Links

### Rule

The audit reports every link.

### Importance

Word turns a typed web or email address into a link by itself, and a link keeps the address it was made with, whatever text it shows. When a typed email address is replaced with a merge tag, a link on it still opens the old address.

### Standing

29 findings in 25 templates, 23 of them to the firm's website and 6 to email addresses.

### Remediation

The audit reports the links but doesn't name a correction.
