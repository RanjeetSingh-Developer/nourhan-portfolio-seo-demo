---
checkout:
  fetch: ["*"]
  fetch-depth: 0
runtimes:
  node:
    version: "22"
tools:
  web-fetch: {}
network:
  allowed:
    - defaults
    - node
    - github
---

# SEO implementation runtime

This import enables repository checkout, Node.js for discovered build commands, package
install network access, and web fetch. It does not hardcode a website framework. Other
stacks can add the matching `runtimes` entry in the workflow that needs it. Native web
search depends on the engine selected in `shared/seo-engine.md`.
