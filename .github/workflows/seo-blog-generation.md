---
description: Analyze blog architecture from source and implement approved blog SEO changes on the current branch.
intent: Improve or add blog SEO only when the repository architecture supports it, then submit a reviewed pull request from the current branch.
on:
  workflow_dispatch:
permissions:
  contents: read
  issues: read
  pull-requests: read
strict: true
engine: codex
model: openai/gpt-6.1-sol
imports:
  - shared/seo-agent-runtime.md
checkout:
  fetch-depth: 0
network:
  allowed:
    - defaults
    - node
safe-outputs:
  create-pull-request:
    title-prefix: "[SEO Blog] "
    draft: true
    max: 1
    preserve-branch-name: true
    base-branch: main
    allowed-files:
      - "src/**"
      - "public/**"
      - "app/**"
      - "pages/**"
      - "content/**"
      - "blog/**"
      - "Seo Agent/sites/**"
  push-to-pull-request-branch:
    target: "*"
    required-title-prefix: "[SEO Blog]"
    max: 1
  create-issue:
    title-prefix: "[SEO Blog] "
    max: 1
---

# Blog Generation

If the current branch is `main`, stop and create one issue asking for a rerun on the
review branch.

Run `blog-seo-agent` first. If the inventory shows no blog architecture, do not invent
one. Create an issue describing the gap and `noop` unless an approved plan explicitly
adds blog structure.

If blog work is in scope, follow the implementation and verification workflow, then
open or update a draft pull request from the current branch into `main`. Never merge.
Never deploy.
