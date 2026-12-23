# Workflow: SEO Implementation

Apply approved SEO changes in the current branch, verify them, then open or update a
pull request into the configured base branch.

## Preconditions
- Active site passed setup.
- An approved implementation plan exists in `{work}/project-plans/`.
- Current branch is not `base_branch`.
- Do not create a new branch for this run.

## Order
1. conflict-resolution-agent checks branch and working tree.
2. Matching implementation agents run sequentially when they share files.
3. code-verification-agent
4. seo-verification-agent
5. build-test-verification-agent
6. conflict-resolution-agent rechecks the diff
7. Open or update one pull request from the current branch into `base_branch`

## Failure handling
Return failed checks to the relevant implementation agent. Retry at most 2 times.
If checks still fail, do not claim success. Report the remaining issues.

## Delivery rules
- Humans review and merge.
- Do not merge.
- Do not deploy.
- Do not commit to `base_branch`.
