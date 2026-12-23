# Growth Ops Agents

An AI-powered SEO operations framework. Specialized agents analyze, prioritize, optimize, validate, and report on SEO performance using real data, for one or more websites. Claude Code is the primary runtime; the framework itself is provider-independent (see `providers/`).

## What it does

- Analyzes SEO performance data to find high-impact opportunities
- Audits technical SEO (crawlability, indexing, Core Web Vitals, structured data)
- Analyzes competitors and generates actionable SEO briefs
- Creates content strategy and structured content briefs
- Writes SEO/AEO/GEO-optimized content
- Optimizes existing content based on performance data
- Validates quality, facts, and tone before publishing
- Generates recurring performance reports (n8n-ready for scheduling)
- Tracks competitor ad creative weekly (Meta + LinkedIn Ad Libraries, angle mix, durable ads, new creative)
- Prioritizes everything into a structured execution backlog

## Architecture

```
AGENTS.md        -> provider-neutral entry point
CLAUDE.md        -> Claude Code entry point (imports AGENTS.md)
core/            -> rules, loading protocol, registry, collaboration, output contracts
agents/          -> 11 agents (10 SEO agents + setup), each owns one responsibility
skills/          -> 13 focused skills, agents declare which they use
standards/       -> data integrity, writing, security and approvals
workflows/       -> multi-agent procedures (setup, full analysis, content, reports)
integrations/    -> capability-to-tool mapping, n8n scheduling pattern
providers/       -> Claude Code, Cursor, ChatGPT, custom API notes
templates/site/  -> blank site config used by setup
sites/<site-id>/ -> one website's config plus its work/ outputs (n8n-ready)
.claude/commands -> Claude Code slash commands (/setup)
```


## Setup

```
/setup <site-id>
```

Interviews you about your site, tools, brand, and strategy. Creates `sites/<site-id>/` from `templates/site/` and unlocks all agents for that site. Nothing runs against placeholder data. Outside Claude Code, ask the agent to "run site setup for <domain>".

A fictional demo site, `sites/trackly/`, shows a complete configuration and real pipeline outputs.

## Quick start

After setup:

```
"Run an SEO analysis on my site"
"Audit technical SEO for [url]"
"Analyze competitors for [keyword]"
"Create a content brief for [topic]"
"Generate a weekly SEO report"
```

## Tools this system works with

All optional. Everything works with free built-in web search by default.

| Tool | Cost | What it adds |
|---|---|---|
| Google Search Console | Free | Your own ranking and click data |
| DataForSEO | Pay-per-call | Keyword and SERP data |
| GA4 | Free | Traffic and conversion data |
| Firecrawl / Apify | Low cost | Competitor page scraping |
| Airtable / Google Sheets | Free tier | Project tracking |

## n8n-ready

The reporting agent's output format is designed for automated pickup. Add an n8n workflow later to trigger weekly reports and forward to Slack or email. See `integrations/n8n.md` for the pattern.
