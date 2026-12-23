---
description: Keyword research and page mapping from the saved site inventory.
intent: Give the SEO team a keyword-to-page map grounded in repository content and current search intent, without changing source files.
on:
  workflow_dispatch:
permissions:
  contents: read
  issues: read
strict: true
engine: codex
model: openai/gpt-6.1-sol
imports:
  - shared/seo-agent-runtime.md
tools:
  web-search: {}
  web-fetch: {}
safe-outputs:
  create-issue:
    title-prefix: "[SEO Keywords] "
    max: 1
---

# Keyword Research

Load the active site inventory, then run `keyword-research-agent`. Use competitor
research only when needed to judge intent. Do not invent search volume or difficulty.
Do not modify application source.

Create one issue with the keyword map, cannibalization risks, and recommended pages.
If setup is incomplete, `report_incomplete`.
