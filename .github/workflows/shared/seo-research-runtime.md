---
checkout:
  fetch-depth: 0
tools:
  web-search: {}
  web-fetch: {}
network:
  allowed:
    - defaults
    - github
  hosted-web:
    blocked:
      - localhost.localdomain
---

# SEO research runtime

Enables Codex hosted web search and fetch for analysis workflows. `network.allowed` does
not constrain hosted web destinations. If hosted web or fetch fails, the workflow must
continue with repository analysis and report the limitation instead of inventing findings.
