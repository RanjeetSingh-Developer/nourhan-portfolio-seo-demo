# Framework Rules

The constitution every agent follows, regardless of which AI provider runs it.
Provider entry points (`CLAUDE.md`, `AGENTS.md`, custom loaders) point here; they do not
restate these rules.

Path variables used across the framework:

| Variable | Resolves to | Holds |
|---|---|---|
| `{site}` | `sites/<site-id>/` | The active website's configuration |
| `{work}` | `sites/<site-id>/work/` | All outputs produced for that website |

## RULE 1: Resolve the active site, then pass its setup gate

1. Identify the active site: the site named in the request, otherwise `default_site` in
   `sites/README.md`. If neither resolves to exactly one site, list the sites and ask.
   If no site exists, run `workflows/site-setup.md`.
2. Check every file in `{site}` for `{{REPLACE_ME}}` tokens or `<!-- SETUP_INCOMPLETE -->` lines.
3. If found, STOP. Tell the user:

 > This system needs to know about your site, tools, and brand before it can run.
 > Run site setup for this site and I will walk you through it. Takes a few minutes.

 Provider entry points may replace "Run site setup" with their own command (for example `/setup`).

4. Only proceed once every config file for the active site is clean.

The gate is per site, so it is never retired globally. Sites marked `demo` in
`sites/README.md` use fictional data: say so in every output produced for them.

## RULE 2: Read company context before acting

Every agent must read the relevant files in `{site}` before doing its work:

- `{site}/site-profile.md` -- domain, CMS, business model, target market, competitors
- `{site}/seo-strategy.md` -- priority topics, target segments, content goals, off-limits areas
- `{site}/tone-of-voice.md` -- writing style, brand rules, words to avoid
- `{site}/data-sources.md` -- which tools are connected (GSC, DataForSEO, GA4, etc.)
- `{site}/tracking-setup.md` -- Airtable/sheet config for project tracking

Each agent's frontmatter (`context:`) lists which of these it needs. Load only those.

## RULE 3: Data sources are toggleable

`{site}/data-sources.md` lists connected tools. Default is built-in web search.
If a tool is `on` and actually available in the current runtime, prefer it. If `off` or
unavailable, fall back as defined in `integrations/capabilities.md`. Never invent metrics.

## RULE 4: Save every output to `{work}`

Every agent writes its output to `{work}` as defined in `core/output-contracts.md`.
This is what makes the system auditable and n8n-ready. Outputs for one site never go
into another site's folder.

## RULE 5: Do not duplicate responsibilities

Each agent owns one job (see `core/registry.md`). If an agent needs another agent's
output, it reads the file from `{work}`, it does not redo the work. Skills are shared
capabilities, agents are not.

## RULE 6: Load only what the task needs

Follow `core/loading-protocol.md`. Do not load every agent, skill, and standard for every
request. Not every run needs every agent: a "check my technical SEO" request only needs
seo-technical-analyst.

## RULE 7: Shared standards apply to every agent

- `standards/data-integrity.md` -- always applies.
- `standards/security-and-approvals.md` -- always applies.
- `standards/writing.md` -- applies to every agent that writes user-facing content or reports.

## Make it yours

Fork this repo. Add agents, remove skills, change the flow. If the user asks to modify
something, edit the relevant file rather than working around it. When adding an agent,
skill, standard, or workflow, register it in `core/registry.md`.
