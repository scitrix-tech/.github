# Scitrix development workflow

How people and agents develop software at Scitrix. This file is the single source of truth.
Each repo copies the block below into its `CLAUDE.md`; CI fails when the copy drifts.

## The block (copied verbatim into every repo's `CLAUDE.md`)

<!-- dev-workflow:begin (source: scitrix-tech/.github/DEV-WORKFLOW.md; CI checks this block) -->
## How we develop (Scitrix)
Two sizes of work. Decide which one before you start.

- **Default** (fixes, features inside one repo, docs, infra): no document before code. In the PR, say what
  changed and why; add tests where logic changes; ask a fresh reviewer subagent to check the diff. Someone
  other than the author reviews the PR before merge.
- **Contract** (new or changed API endpoint, database schema or migration, change across repos, breaking
  change in scitrix-logger): first open a plan PR with `specs/NNN-name/plan.md` (max 2 pages: intent,
  contract, risks, test plan) in the repo that leads the change. Write no code until someone other than the
  author approves it.

Never push to `develop` or `main` directly. Conventional Commits; CI checks them.
Full workflow and plan template: https://github.com/scitrix-tech/.github/blob/main/DEV-WORKFLOW.md
<!-- dev-workflow:end -->

## Plan template (contract work)

Save as `specs/NNN-name/plan.md`. Two pages at most.

1. **Intent**: the problem and who it affects, in a few sentences.
2. **Contract**: the endpoint, schema or interface being added or changed, with request/response shapes or DDL.
3. **Risks and rollback**: what can break, who is affected, how to undo it.
4. **Test plan**: how we will know it works.
5. **Affected repos and order**: for example backend first, then `pnpm schema:update` in mia, then the UI.

Approval: an APPROVED review from someone other than the author, or a `/approve-plan` comment from the
designated reviewer when agents open PRs with the author's account.

## Branches and PRs

- Branch names: `type/scope/description` (types: `feat`, `fix`, `refactor`, `docs`, `test`, `chore`, `ci`, `perf`).
- Open PRs into `develop`. Promote `develop` to `main` by PR when testing is validated.
- Hotfixes branch from `main` and are merged back to both `main` and `develop`.
- Delete feature branches after merge.

## Knowledge

Org knowledge lives in the Scitrix knowledge base (https://kb.scitrix.tech/) and its source repo, branch `develop`.
If you cannot read it, proceed anyway and say so in the PR.

## Code rules CI does not check

- YAGNI: build what the task needs, nothing more.
- Extract shared code only after the third use.
- Code, comments, docs, commits and PR text are in English.
- User-facing strings go through i18n, in every supported language.
- Comments explain why, not what.

## Old specs

`specs/NNN-*` folders written with spec-kit stay as history. Nobody rewrites them.
