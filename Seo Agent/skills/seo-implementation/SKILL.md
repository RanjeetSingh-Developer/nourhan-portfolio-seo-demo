---
name: seo-implementation
description: Apply approved SEO recommendations to website source files while preserving architecture and conventions.
---

# SEO Implementation

Edit source only after an approved implementation plan exists.

## Rules
- Read `{site}/repository-profile.md` and follow the discovered stack and conventions.
- Change only files listed in the plan.
- Reuse existing components, content sources, and styles.
- Keep behavior intact. Do not refactor unrelated code.
- If the architecture has no blog, routing, or CMS for the requested page type, stop and
  report the missing structure instead of inventing a new application architecture
  unless the plan explicitly approves that structure.
- Save a change log to `{work}/implementations/`.
- Do not verify your own work. Hand off to the verification agents.
