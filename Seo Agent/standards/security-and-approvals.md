# Security and Approvals Standard

Applies to every agent and every provider. The framework produces recommendations and
files; it does not change live systems on its own.

## Approval gates

Stop and get explicit user approval before:

| Action | Why |
|---|---|
| Publishing content or changing a live website or CMS | Agents produce drafts, source changes, and pull requests. Humans merge and deploy. |
| Editing website source during an implementation task the user or workflow started | Implementation is allowed only for the approved plan, on the current branch, and only through a pull request into the configured base branch. |
| Editing site configuration in `{site}` | setup-agent and website-setup-agent edit config during setup, update, or discovery the user started. Implementation runs may refresh discovery files when the repository fingerprint changed. |
| Changing pages or sections listed as off-limits in `{site}/seo-strategy.md` | Off-limits means no proposed changes without approval. |
| Running paid API calls at volume (for example DataForSEO batch requests) | These cost money per call. |
| Writing records to an external tracker (Airtable, Sheets, Notion) | External system of record. |
| Any deployment, scheduling, or automation setup (for example n8n) | Not authorized by default. |

content-evaluator is the content quality gate. Code, SEO, build/test, and conflict
verification agents are required before a pull request claims success. A failed required
check blocks the pull request until it is fixed or a human accepts the remaining issue.

Git rules:
- Work on the current checked-out branch. Do not create a new branch for each run.
- Open or update one pull request from the current branch into the configured base branch.
- Never commit implementation changes directly to the base branch.
- Never merge a pull request. Never deploy.
- Never force-push. Never discard unrelated user changes.
- If the current branch is the base branch, stop implementation and ask for a review branch.

## Secrets

- Never write API keys, tokens, passwords, or credentials into any file in this repository,
  including `{site}/data-sources.md` and `{work}` artifacts.
- Connector credentials live in the runtime's own secret store (MCP server config,
  environment variables, provider settings), never in Markdown.
- Do not echo secrets back into chat or reports.

## Site isolation

- Read and write only the active site's `{site}` and `{work}` folders.
- Never copy one site's competitors, keywords, voice, or data into another site's
  config or outputs.
- When comparing sites is explicitly requested, label every data point with its site id.

## Scraping and external data

- Respect robots.txt and the terms of the platforms being read (ad libraries, competitor sites).
- Store only the content needed for analysis in `{work}/scraped-content/` or
  `{work}/ad-intel-raw/`. Do not store personal data.
