# Security and Approvals Standard

Applies to every agent and every provider. The framework produces recommendations and
files; it does not change live systems on its own.

## Approval gates

Stop and get explicit user approval before:

| Action | Why |
|---|---|
| Publishing content or changing a live website, CMS, or repository | Agents produce drafts and recommendations. Humans publish. |
| Editing site configuration in `{site}` | Only setup-agent edits config, and only during a setup or update the user started. |
| Changing pages or sections listed as off-limits in `{site}/seo-strategy.md` | Off-limits means no proposed changes without approval. |
| Running paid API calls at volume (for example DataForSEO batch requests) | These cost money per call. |
| Writing records to an external tracker (Airtable, Sheets, Notion) | External system of record. |
| Any deployment, scheduling, or automation setup (for example n8n) | Not authorized by default. |

content-evaluator is the last quality gate before publishing. Its "not ready" verdict
blocks publishing until resolved or explicitly overridden by the user.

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
