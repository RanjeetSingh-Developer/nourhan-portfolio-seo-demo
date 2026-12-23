---
description: Implement approved technical SEO fixes on the current branch after source analysis and verification.
intent: Correct technical SEO issues in repository source through a reviewed pull request from the current branch.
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
    title-prefix: "[SEO Technical] "
    draft: true
    max: 1
    preserve-branch-name: true
    base-branch: main
    allowed-files:
      - "src/**"
      - "public/**"
      - "app/**"
      - "pages/**"
      - "robots.txt"
      - "sitemap.xml"
      - "Seo Agent/sites/**"
  push-to-pull-request-branch:
    target: "*"
    required-title-prefix: "[SEO Technical]"
    max: 1
  create-issue:
    title-prefix: "[SEO Technical] "
    max: 1
---

# Technical SEO Improvement

If the current branch is `main`, stop and create one issue asking for a rerun on the
review branch.

Otherwise run technical analysis from source, write a plan, implement approved technical
fixes, verify, and open or update a draft pull request from the current branch into
`main`. Never merge. Never deploy.
