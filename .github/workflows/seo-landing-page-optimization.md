---
description: Analyze landing pages from source, implement approved improvements on the current branch, verify, and open a review pull request.
intent: Improve landing-page SEO in source through a reviewed pull request from the current branch, without merging or deploying.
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
    title-prefix: "[SEO Landing] "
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
      - "Seo Agent/sites/**"
  push-to-pull-request-branch:
    target: "*"
    required-title-prefix: "[SEO Landing]"
    max: 1
  create-issue:
    title-prefix: "[SEO Landing] "
    max: 1
---

# Landing Page Optimization

If the current branch is `main`, stop implementation and create one issue asking the
SEO team to rerun this workflow on the review branch. Do not create a new branch.

Otherwise:
1. Run landing page analysis from source.
2. Write an implementation plan.
3. Run `Seo Agent/workflows/seo-implementation.md` with the landing-page implementation agent.
4. Verify code, SEO, build/test, and git scope.
5. If an open `[SEO Landing]` pull request already exists for this branch, push to it.
   Otherwise open a draft pull request from the current branch into `main`.

The pull request body must list changed files, SEO improvements, keywords, verification
results, and remaining issues. Never merge. Never deploy.
