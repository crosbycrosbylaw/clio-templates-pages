---
title: Calculated fields
---

Some templates ask Word to work something out: whether to print "child" or "children", or which placeholder to show when information is missing. Word calls these instructions fields. This rule finds templates that contain them but do not tell Word to update them when the document opens.

## Why it matters

When Clio generates a **PDF**, it works out each calculation, and the result is correct.

When Clio generates a **Word document**, it leaves the calculation for Word. Until Word updates the fields, the document shows whatever result was saved in the template, which may be wrong for the matter. A setting in the template tells Word to offer the update as soon as the document is opened.

!!! note "What staff see"
    When a document with this setting is opened, Word asks whether to update its fields. Choose **Yes**. The calculated text is then correct.

## Where things stand

Eight templates contain calculations of this kind. Seven have the setting:

- Entry of Appearance
- Notice of Filing
- Notice of Motion
- Petition for Dissolution of Marriage - with Children
- Petition for Temporary Allocation of Parenting Time
- Petition for Temporary Child Support and Maintenance
- Petition for Temporary Sole and Exclusive Possession of the Marital Residence

One does not: Letter to Client - Introductory Welcome. When a matter has no case number, or no Petitioner or Respondent name, the Word version shows nothing where the placeholder belongs.

**Correction:** turn the setting on.

More templates will need it under this proposal, because the [children](../migration/children.md) wording is calculated in the same way.
