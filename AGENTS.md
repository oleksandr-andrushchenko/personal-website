# Repository agent instructions

## Review and delivery authorization

- Leave changes unstaged and uncommitted for the user to review.
- Staging, commits (including amendments), pushes, merges, rebases, reverts,
  tags/releases, pull requests, deployments, and other publishing actions require
  an explicit user command for that specific action.
- Implementation requests, passing checks, and guidance about organizing commits
  do not authorize these actions. Authorization for one action does not authorize
  another; a commit command does not authorize a push or deployment.
- Questions about commands (for example, "make deploy-site-files?") request an
  explanation or validation, not execution.
- When explicitly instructed to commit, split changes by logical concern. Include
  the relevant tests or documentation and only the authorized files/hunks.

## CDN cache invalidation

- Cache invalidation requires explicit authorization separate from an upload.
  List only the exact paths of specific changed files. Never invalidate `/*`,
  directory wildcards, or an entire distribution; preserve unrelated cached assets.
- This repository's `make drop-cdn-cache` currently invalidates `/` and
  `/index.html`. Use it only when those paths are affected and explicitly authorized;
  other changed files require their own exact paths. Never expand it to wildcards.
- `make deploy` includes `drop-cdn-cache` as well as code, site, and infrastructure
  deployment. Inspect the full scope before execution; do not use this aggregate
  target when authorization covers only some of those actions.

## Committing and deploying alongside unrelated changes

- When authorized to commit and deploy only the current task, prefer the
  stash → isolate → commit → deploy → stash-apply workflow. This workflow does not
  itself authorize any delivery action.
- Coordinate a pause in parallel edits during the swap. Record the starting commit,
  index state, and changed/untracked file contents so restoration can be verified.
  If task changes share files with unrelated work, save a task-only patch outside
  the stash (for example under `/tmp`), including new task files, and reverse only
  that patch first. This leaves only unrelated work to stash.
- Use `git stash push --include-untracked` with a descriptive message, record its
  stash commit ID, and verify success and a clean working tree before applying the
  task patch. Do not use `--all`: ignored environment files and local configuration
  must remain available. Stop dependent steps if any command fails.
- Apply only the task patch, run appropriate checks, inspect the staged diff, and
  commit only its explicit files/hunks. Deploy from that isolated state.
- Ignored inputs remain present after stashing. Review them before deployment:
  `.env`, `src/data.json`, `src/routes.json`, and ignored static assets can affect
  the generated site. A clean Git status alone does not isolate these inputs.
- Restore unrelated work with `git stash apply <recorded-stash-id>`, even if
  deployment fails or is blocked. Retain the stash until restoration is verified;
  resolve conflicts without discarding unrelated edits. Verify original contents
  and index state, leaving originally unstaged work unstaged. Restore once all
  deployment inputs have been captured/uploaded, and verify deployment completion
  and live behavior before reporting success.

## Repository deployment knowledge

- The Makefile includes and exports `.env`; this repository does not use the
  separate `.env.prod` bootstrap or production-configuration tooling from
  `../promptcatalog-2`. Keep credentials and local configuration out of commits
  and command output.
- `make generate-site-files` runs `src/generate.py` in the running Compose `app`
  service and rebuilds `.site-build`. `make deploy-site-files` generates the site
  and syncs that directory to the site S3 bucket with `--delete`. Review the full
  generated output and proposed deletions before an authorized upload.
- `make deploy-code-files` builds ZIPs in `.code-build` and syncs them to the code
  S3 bucket with `--delete`. Uploading a ZIP alone does not verify that Lambda is
  running the new code. `cf.yml` uses the fixed key `contact-form-function.zip`;
  verify the intended Lambda code update explicitly.
- `make deploy-infra`, `make deploy-code-infra`, and `make deploy-cert-infra`
  deploy separate CloudFormation stacks. The certificate deployment uses
  `us-east-1`; site and code stacks use `AWS_REGION`.
- For infrastructure-only changes, compare the starting template with production,
  preserve existing stack parameters, code locations, and tags, and override only
  intended values. Review a change set before execution; do not blindly run
  `make deploy-infra` when local `.env` values could introduce unrelated updates.
  Preserve any existing template-upload bucket needed for large templates.
- `aws cloudformation execute-change-set` returns no JSON body on success. Use
  its exit status and verify change-set/stack status; never repeat a mutation only
  because a response wrapper failed to parse the empty success output.
- Keep verification appropriate to the change. Check formatting with
  `git diff --check`; for functional changes, run available relevant checks and
  inspect generated output or affected behavior. Do not import the sibling
  repository's test commands or worktree tooling as if they existed here.
- Record useful, durable repository conventions and build/deployment requirements
  in this file when new work reveals them.

## Site content configuration

- Configure user-facing text and per-section settings in `src/data.json`, not
  as hardcoded values or fallback text in Jinja templates. Optional configured
  text should be omitted from the rendered output when absent or empty.
