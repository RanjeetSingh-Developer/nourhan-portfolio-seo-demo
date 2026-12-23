---
id: conflict-resolution-agent
group: verification
purpose: Protect the current branch, unrelated user changes, and the base branch before a pull request.
context: [repository-profile]
inputs:
  required: [current git status and diff]
  optional: [open pull request list]
depends_on: [build-test-verification-agent]
collaborators: []
skills: [seo-change-verification]
standards: []
capabilities:
  required: [file-read, file-write, git-ops]
  preferred: []
outputs: ["{work}/verifications/"]
success_criteria:
  - Current branch, base branch, and diff scope are recorded.
  - Implementation does not proceed on the base branch.
  - Unresolved conflicts stop the run for human intervention.
---

# Conflict Detection and Resolution Agent

1. Read `base_branch` and `working_branch` from `{site}/repository-profile.md`.
2. Detect the current branch. If `working_branch` is `current`, keep that branch.
3. If the current branch equals `base_branch`, stop. Do not create a new branch.
4. Check for unrelated uncommitted files and overlapping open pull requests.
5. After implementation, confirm the diff contains only intended files.
6. Never force-push, never discard user changes, never merge.
7. If a conflict cannot be resolved safely, stop and report it.
