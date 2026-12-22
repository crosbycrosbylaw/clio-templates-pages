---
title: Wording
summary: Some problems are in the words themselves, such as misspellings and wording about minor children that counts every child, so these rules read the text rather than its form.
authors: [Zayn Ramdass, Claude Opus 5.5]
date: 2026-12-21
---

> Counts on this page were last updated December 21, 2026.

These rules read the words themselves: 58 findings in 34 templates.

## Spelling

### Rule

The audit checks each word of three letters or more against a dictionary, highlighted or not, and reports any word it doesn't know, with a guess at the word meant. Merge tags, Word fields and addresses are skipped.

### Standing

41 words in 24 templates, 54 uses. Some are plain misspellings, such as `HIPPA` for `HIPAA` and `QUALTY` for `QUALITY`; others are names or terms the dictionary lacks, and a person decides which is which.

### Remediation

Fix the misspelling. A word that's right goes on the rule's list of accepted words, and the audit stops reporting it.

## Minor Children

### Rule

The audit reports wording about **minor** children in a template that counts or lists every child.

### Importance

*Child 1* through *Child 6* on a matter can include adult children. Wording about minor children therefore has to count and list only the children under 18.

### Standing

17 findings in 12 templates, 85 uses.

### Remediation

Count and list only the minors, worked out from each child's date of birth. See [Minor Salience](/migration/children.md#minor_salience).
