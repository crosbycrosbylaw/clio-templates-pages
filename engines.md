---
title: Engines
summary: Two programs carry the cleanup, one that measures the templates against the standard and one that corrects them, so the work can be repeated whenever the standard or the templates change.
authors: [Claude Opus 5.5]
date: 2026-12-21
---

Fixing templates one at a time doesn't hold: a template fixed today can be found wanting tomorrow, once a new issue is noticed elsewhere. The cleanup instead rests on two programs that work over the whole library at once, and on a written standard that both of them follow.

## Audit

The audit engine compares every template with the standard and lists each difference as a finding. It only reads, so it can be run at any time to see where the library stands. It's built and in use; [Audit](/methodology/audit.md) describes how it works, and [Rules](/rules/index.md) describes what it checks.

## Change

The change engine applies the corrections the audit names, on a separate copy of the templates. It isn't built yet; [Change](/methodology/change.md) holds its outline.

## Order of Work

No template in Clio is corrected until the change engine has run over a full copy of the templates and the audit reports that copy clean, apart from the findings the firm has chosen to allow.
