# giskard-skills: install source and release wiring (ENG-2302)

Facts only, gathered 2026-12-09 from `origin/main` (311817e) of Giskard-AI/giskard-skills and read-only local clones of giskard-docs and llm-hub.

## 1. How the repo is consumed

| Channel | Source ref | Pin? | Evidence |
|---|---|---|---|
| `npx skills add Giskard-AI/giskard-skills --skill <name>` | Repo default branch (currently `main`), no ref in the command | No | README.md install table; same command copied in giskard-docs and llm-hub (below) |
| Claude Code plugin: clone, then `claude --plugin-dir ./giskard-skills` | Whatever the user cloned (default branch) | No | README.md "Install as a Claude Code Plugin" |
| `.claude-plugin/plugin.json` and `.grok-plugin/plugin.json` | In-repo manifests, must stay identical | n/a | AGENTS.md; both say version 1.7.2 |
| xAI plugin marketplace | Pinned SHA in the marketplace repo (AGENTS.md says "pin a published commit SHA") | Yes (SHA) | AGENTS.md "New plugin or marketplace support" |
| giskard-docs discovery catalog `/.well-known/agent-skills/index.json` | A commit or tag passed by hand to `scripts/sync-agent-skills.mjs <skills-repo> <published-commit-or-tag>` | Yes (commit), archives are rebuilt and hosted on docs.giskard.ai | giskard-docs README "Updating the skill discovery index"; script resolves `${ref}^{commit}` |

No Claude Code `marketplace.json` exists in the repo (`.claude-plugin/` holds only `plugin.json`). There is no `ref`/`#branch` in any install command.

## 2. Versions, tags, releases

- Plugin version lives only in the two manifests: `1.7.2` in both.
- Git tags: none (`git ls-remote --tags` empty). GitHub releases: 0.
- AGENTS.md: "Bump the plugin version for a release that changes shipped skills or resources"; versions must stay synchronized; CI-only changes need no bump. Bumping is manual in the PR; nothing automates tagging or releasing.
- An org ruleset "Release tags" (below) protects `refs/tags/v*` from update and deletion, but no `v*` tag exists yet.
- Only 26 commits on main; version history starts with "feat: [ENG-1526] create claude plugin (#8)".

## 3. CI

Only workflow in the repo: `.github/workflows/plugin-smoke.yml` ("Plugin smoke tests").
- Triggers: `pull_request` (any base branch), `push` to `branches: [main]`, `workflow_dispatch`.
- Matrix jobs: packaging, claude (`claude-code@2.1.263 plugin validate .`), grok (pinned xAI indexer SHA), skills (`skills` CLI install into a temp project for claude-code, cursor, grok, compared to tracked files).
- Everything is pinned (actions by SHA, tools by version). The smoke test installs from a local snapshot, not from GitHub, so it never exercises the real `main` install path.
- Renovate: `renovate.json` extends `github>Giskard-AI/.github` (org preset not inspected). Recent history shows Renovate PRs (action and dependency bumps) landing on `main`.
- Not a workflow in this repo, but enforced by org ruleset: `.github/workflows/zizmor-scan.yml` from an org-level repo at tag v2.4.0.
- No release, publish or tag workflow.

## 4. Hard-coded `main` references

In giskard-skills (grep of the tree at origin/main):
- `.github/workflows/plugin-smoke.yml:6`: `push: branches: [main]`.
- `AGENTS.md:13`: "on pull requests and pushes to `main`".
- No other branch name in README, manifests, scripts or skills. Install commands carry no ref.

Outside the repo (consumers, `main` tree links and ref-less installs):
- giskard-docs `src/content/docs/start/agent-skills.mdx` lines 30, 50, 66, 84: `https://github.com/Giskard-AI/giskard-skills/tree/main/<skill path>` (4 links). Same file, `npx skills add Giskard-AI/giskard-skills --skill ...` and `git clone https://github.com/Giskard-AI/giskard-skills`.
- giskard-docs also has ref-less `npx skills add` in `oss/scan/how-to/customize-a-scan.mdx`, `oss/solutions/scan-vulnerabilities.mdx`, `hub/ui/setup/agents.mdx`, `hub/sdk/guides/agents-and-knowledge-bases.md`.
- Older giskard-docs worktrees contain a previous index format with raw.githubusercontent URLs pinned to commit 88a5979...; current index points at docs.giskard.ai archives.
- llm-hub: `frontend/src/app/(app)/p/[projectId]/agents/build-agent-setup-prompt.ts:35` (`--skill hub-agent-setup`) and `.../audits/create/build-third-party-import-prompt.ts:27` (`--skill third-party-to-giskard`), asserted verbatim by `frontend/tests/unit/build-agent-setup-prompt.test.ts:16` and `build-third-party-import-prompt.test.ts:55`. Ref-less. No other llm-hub reference (workflows, config).

## 5. How giskard-docs and llm-hub consume it

- giskard-docs: documentation text (install commands and `tree/main` links) plus a generated catalog. The catalog is built by hand with `node scripts/sync-agent-skills.mjs ../giskard-skills <published-commit-or-tag>` (README: "It does not fetch, commit, or push"). The script reads committed files at the given ref, hashes them (SHA-256) and writes tarballs plus `index.json`. Nothing in giskard-docs' CI workflows (`ci.yml`, `zizmor.yml`) refers to giskard-skills.
- llm-hub: embeds the ref-less `npx skills add` command in two prompts the Hub UI shows users. Unit tests pin the command text. Skills version is not referenced.
- `bump-agent-skills`: NOT FOUND. Searched the giskard-docs and llm-hub local clones (including `.claude/`), and `gh search code "bump-agent-skills" --owner Giskard-AI` returned nothing. The nearest thing is the manual `sync-agent-skills.mjs` flow above. It may live in a repo or skill I could not see (private, other org, or user-level).

## 6. Branch protection and rulesets (giskard-skills, public repo, default branch `main`)

- Classic branch protection on main: none (`404 Branch not protected`).
- Rulesets (all org-sourced, enforcement active, no bypass actors listed):
  1. "Main basic protection", branch, targets `~DEFAULT_BRANCH` and `refs/heads/main`: no deletion, no force-push (non_fast_forward), linear history required, PR required (1 approval, code-owner review required, squash or rebase only), required status check "GitGuardian Security Checks" (not enforced on create). CODEOWNERS: `* @Giskard-AI/r-d`.
  2. "Release tags", tag, targets `refs/tags/v*`: no update, no deletion.
  3. "zizmor Gate", branch, targets `~DEFAULT_BRANCH` only: required workflow zizmor-scan.yml (org repo id 1156965581, tag v2.4.0, sha 599dc0b), not enforced on create.
- Required checks list does not include "Plugin smoke tests", so it is not a merge requirement today.
- Ruleset detail was read via the repo-level rulesets endpoint (the org endpoint needs `admin:org`).

## 7. What would change if development moves to `dev` and the install source stays `main`

Mechanics (derived from the facts above; no decision implied):
- Ref-less installs and the Claude plugin clone follow the default branch. If the GitHub default branch switches to `dev`, `npx skills add Giskard-AI/giskard-skills` and `git clone` would silently start serving `dev`. If the default stays `main`, they keep serving `main`. This is the main silent-change risk; consumers (docs, llm-hub, README) have no `--ref` or branch argument to fall back on.
- Ruleset 1 targets `~DEFAULT_BRANCH` and `refs/heads/main`; ruleset 3 targets only `~DEFAULT_BRANCH`. Changing the default to `dev` moves the zizmor gate and the `~DEFAULT_BRANCH` half of ruleset 1 to `dev`, while `main` keeps ruleset 1 through its explicit name but loses the zizmor gate.
- `plugin-smoke.yml` runs on PRs (any base) and on push to `main` only. With work landing on `dev`, there would be no push-time run on `dev` (PR runs still occur), and a `dev` to `main` promotion PR would be validated by the `pull_request` trigger.
- Renovate follows the default branch unless configured otherwise (the org preset was not inspected).
- Plugin manifest version is bumped in PRs; with no tags or releases, "released" currently means "merged to main". A `dev` branch would carry bumped manifests ahead of `main`.
- giskard-docs `tree/main/...` links stay valid if `main` keeps the skill paths. The docs catalog is pinned by commit, so it is unaffected by branch moves as long as the commit stays reachable upstream.
- llm-hub prompts and tests contain no branch name, so they are unaffected by the branch change except through the default-branch effect above.
- Open branches: 11 feature, claude and cursor branches exist on the remote; PR #37 (`feature/eng-1989-...`) was last in CI.

## Method and gaps

Sources: git and `gh api` against Giskard-AI/giskard-skills; local read-only clones `~/work/giskard-docs` (branch `cursor/docs-refresh-oss-v3.0.1-b85e` checked out; remote main c162acd) and `~/work/llm-hub`; `gh search code` across the org. Not verified: org-level Renovate preset, the content of the zizmor workflow, any repo outside the two named, GitHub org settings that may force protections beyond rulesets.
