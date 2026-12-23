---
description: Implement an approved SEO plan on the current branch, verify it, and open or update a review pull request.
intent: Apply already approved SEO source changes safely on the current branch and submit them for human review.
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
    title-prefix: "[SEO Implement] "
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
      - "robots.txt"
      - "sitemap.xml"
      - "Seo Agent/sites/**"
  push-to-pull-request-branch:
    target: "*"
    required-title-prefix: "[SEO Implement]"
    max: 1
  create-issue:
    title-prefix: "[SEO Implement] "
    max: 1
---

# SEO Implementation and Verification

If the current branch is `main`, stop and create one issue asking for a rerun on the
review branch. Do not create a new branch.

If no approved implementation plan exists, `report_incomplete`.

Otherwise run `Seo Agent/workflows/seo-implementation.md`. Open or update a draft pull
request from the current branch into `main` only after required verification passes.
Never merge. Never deploy.
