---
name: codebase-seo-discovery
description: Discover a website repository's stack, routing, pages, content sources, SEO implementation, and validation commands. Use for first-time setup or when the saved repository fingerprint is stale.
---

# Codebase SEO Discovery

Inspect the repository. Do not assume a framework.

## Discover
1. Languages, frameworks, package manager, and lockfiles.
2. How the app starts, builds, and is tested.
3. Routing or page structure, including single-page anchors if there is no router.
4. Public pages and where their content lives.
5. Metadata, canonicals, robots directives, structured data, sitemap, and robots.txt.
6. Reusable templates and components that control page output.
7. Deployment or hosting files if present.

## Fingerprint
Hash or otherwise record the manifests, routing files, metadata sources, and SEO files
listed in `{site}/repository-profile.md`. If the saved fingerprint still matches, reuse
the inventory.

## Output
Write `{site}/repository-profile.md`, `page-inventory.md`, `seo-implementation-map.md`,
and `validation-commands.md`. Save a discovery report to `{work}/discovery/`.
Do not modify website application source during discovery.
