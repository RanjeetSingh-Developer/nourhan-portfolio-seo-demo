---
description: First-time website repository discovery and site configuration for the SEO Agent framework.
intent: Make a newly connected website repository ready for reusable SEO automation by storing discovery and site configuration without changing application source.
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
safe-outputs:
  create-pull-request:
    title-prefix: "[SEO Setup] "
    draft: true
    max: 1
    preserve-branch-name: true
    base-branch: main
    allowed-files:
      - "Seo Agent/sites/**"
  push-to-pull-request-branch:
    target: "*"
    required-title-prefix: "[SEO Setup]"
    max: 1
  create-issue:
    title-prefix: "[SEO Setup] "
    max: 1
---

# Website Setup

Run `Seo Agent/workflows/website-setup.md`.

Do not modify application source.

If the current branch is `main`, create one issue that setup discovery is ready and that
configuration changes must be run from a non-main current branch. Do not commit to `main`.

If the current branch is not `main`, write or refresh `Seo Agent/sites/<site-id>/`.
If an open `[SEO Setup]` pull request already exists for this branch, push to that pull
request branch. Otherwise open a draft pull request from the current branch into `main`.

If setup files are already complete and the fingerprint still matches, `noop`.
