# Provider: GitHub Agentic Workflows

Status: adapter for running this framework from `.github/workflows/*.md`.

Markdown files under `Seo Agent/` are instructions. GitHub Agentic Workflows does not
execute them unless the workflow prompt tells the runtime to load this framework.

## Entry point
Start at `Seo Agent/AGENTS.md`. Then follow `core/framework-rules.md` and
`core/loading-protocol.md`. Load only the agents the workflow task needs.

## Mapping

| Framework concept | GitHub Agentic Workflows mechanism |
|---|---|
| Orchestrator | The workflow agent job |
| Site config | `Seo Agent/sites/<site-id>/` |
| Analysis output | GitHub issue through `safe-outputs.create-issue` |
| Implementation delivery | Current branch plus `create-pull-request` or `push-to-pull-request-branch` |
| `repo-read` / `file-read` | Workspace checkout |
| `repo-write` | Agent edits in the workspace; safe outputs publish the diff |
| `web-search` / `web-fetch` | Engine web tools, enabled only for research workflows |
| `build-test` | Discovered commands from `{site}/validation-commands.md` |
| Secrets | GitHub Actions secrets, never Markdown |

## Git rules for this provider
- Check out the branch selected for the run. That is the current branch.
- Do not create a new branch for each run.
- If the current branch is the configured base branch, analysis may continue, but
  implementation must stop.
- Open or update one pull request from the current branch into the base branch.
- Keep pull requests in draft until a human marks them ready.
- Never merge. Never deploy.

## Runtime limits
- One agent job per workflow. Run specialized agents sequentially inside that job by
  reading their Markdown files. Do not copy those files into the workflow body.
- Compile every workflow with `gh aw compile` and commit the `.lock.yml` file.
- Analysis workflows create issues. Implementation workflows create or update pull requests.
