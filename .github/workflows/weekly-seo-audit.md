---
description: Weekly source-first SEO audit that files one review issue and does not change application code.
intent: Give the SEO team a current, evidence-based audit of the website repository without duplicate weekly issues or unsolicited source changes.
on:
  workflow_dispatch:
  schedule: weekly on monday
  skip-if-match: 'is:issue is:open in:title "[SEO Audit]"'
permissions:
  contents: read
  issues: read
  pull-requests: read
strict: true
engine: codex
model: openai/gpt-6.1-sol
imports:
  - shared/seo-agent-runtime.md
network:
  allowed: []
safe-outputs:
  create-issue:
    title-prefix: "[SEO Audit] "
    max: 1
    close-older-issues: true
---

# Weekly SEO Audit

Run `Seo Agent/workflows/codebase-seo-audit.md` for the active site.

This workflow is analysis-only:
- Do not modify application files.
- Do not open a pull request.
- Do not invent rankings, traffic, or competitor metrics.

Create one issue with the executive summary, findings by severity, source evidence,
and recommended next actions. Distinguish source-confirmed issues from checks that
need a live website.

If an open `[SEO Audit]` issue already covers the same findings, `noop`.
