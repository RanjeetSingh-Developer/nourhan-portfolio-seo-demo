---
tools:
  github:
    mode: gh-proxy
    toolsets: [default]
---

# SEO Agent runtime

Load `Seo Agent/AGENTS.md` and follow its loading protocol. Paths inside that framework
are relative to `Seo Agent/`. Read only the agents, skills, standards, and site files
the current task needs.

Active site: use the workflow input when present, otherwise `default_site` in
`Seo Agent/sites/README.md`.

Git rules:
- Use the current checked-out branch.
- Do not create a new branch for this run.
- Read `base_branch` from the site `repository-profile.md`.
- Never merge and never deploy.

If required files are missing, call `report_incomplete`. If there is nothing new to
report or change, call `noop`.
