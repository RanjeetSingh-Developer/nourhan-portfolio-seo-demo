---
checkout:
  fetch: ["*"]
  fetch-depth: 0
runtimes:
  node:
    version: "22"
tools:
  web-search: {}
  web-fetch: {}
network:
  allowed:
    - defaults
    - node
    - github
  hosted-web:
    blocked:
      - localhost.localdomain
---

# SEO implementation runtime

This import enables repository checkout, Node.js for discovered build commands, package
install network access, and Codex hosted web research. It does not hardcode a website
framework. Other stacks can add the matching `runtimes` entry in the workflow that needs it.
