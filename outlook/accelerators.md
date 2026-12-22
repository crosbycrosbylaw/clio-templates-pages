---
title: Accelerators
summary: Accelerators are calculated text that helps staff draft faster without being final document text, so they come as a separate part of the proposal with their own step in Word before a document is edited or filed.
authors: [Claude Opus 5.5]
date: 2026-12-21
---

An accelerator is calculated text that helps staff draft faster but isn't itself final document text. An example is narrowing an open placeholder to the options the matter's information allows, such as the counties that match a client's city and ZIP code. Staff still read and complete the result; the accelerator only shortens the work.

Accelerators are a separate part of the proposal, so the firm can accept the cleanup and the standard without them. The audit has no checks for them.

## Data

An accelerator can only use what's recorded on the matter. Where the information is complete, it does more of the work; where it's missing, the placeholder stays for staff to complete.

## Word Documents

Clio works out each calculation when it generates a PDF. When it generates a Word document, it leaves the calculations for Word, which updates them when the document is opened; see [Fields Word Must Update](/rules/calculated-fields.md#fields_word_must_update).

A calculation stays live after that. Word works it out again whenever the fields update, which replaces any text typed over its result. So before a Word document that uses accelerators is edited or filed, staff turn its calculations into plain text:

1. Select the whole document: **Ctrl+A**.
2. Unlink its fields: **Ctrl+Shift+F9**.

The calculated text then stops changing, and changes typed over it are kept.
