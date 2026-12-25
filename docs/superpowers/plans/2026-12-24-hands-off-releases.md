# Hands-off Releases Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** A releasable commit on `main` reaches NuGet without a manual merge of the release PR.

**Architecture:** Extend `.github/workflows/release.yml` with an auto-merge step and a forced-version job, and add `.github/workflows/pr-title.yml`. All logic is inline bash in the workflows.

**Tech Stack:** GitHub Actions, bash, `gh`, `jq`.

**Spec:** `docs/superpowers/specs/2026-12-24-hands-off-releases-design.md`

## Global Constraints

- No Node scripts or committed test harness.
- No ruleset or repository setting changes.
- Release credential: `secrets.RELEASE_PLEASE_TOKEN`, reaching shell only as `GH_TOKEN` or `token:`.
- Typed input and PR title reach shell through `env`, never `${{ }}` inside `run:`.
- Release tag format: `UpdownDotnet-v<version>`.
- Commits carry no `Co-Authored-By` trailer.
- Jobs run on `ubuntu-22.04`.

## Review Focus

- A push to `main` with no open release PR (most pushes, and the release merge itself): the step succeeds and does nothing.
- `release-as` that is malformed or multi-line (`1.2`, `v2.3.0`, `2.3.0\nfoo`): refused, nothing pushed.
- `release-as` not above the current version (`2.2.5`, `2.2.4`, and `2.10.0` must count as above `2.9.0`).
- A forced dispatch must not also run `publish`.
- A PR title containing shell characters (`` fix: `x` $(y) ``): judged as text, never executed.

## Testing

Each `run:` block is extracted by step name with `ruby -ryaml` into the scratchpad and run with a stub `gh` first on `PATH` that logs its arguments. The harness is not committed.

---

### Task 1: Auto-merge the release PR

**Files:**
- Modify: `.github/workflows/release.yml` (`release-please` job)

**Interfaces:**
- Produces: a step named `Keep the release PR current and auto-merging`, after the release-please step.

- [ ] **Step 1: Write the harness checks and see them fail** (step does not exist yet)
  - stub `gh pr list` prints nothing: exit 0, no `update-branch` or `merge` call
  - stub prints `91`: calls `pr update-branch 91`, then `pr merge 91 --auto --squash`, in that order
  - `update-branch` exits 1: step exits non-zero
- [ ] **Step 2: Add the step.** `env: GH_TOKEN, GH_REPO: ${{ github.repository }}`. Find the PR with `gh pr list --state open --base main --head release-please--branches--main--components--UpdownDotnet --json number --jq '.[0].number // empty'`.
- [ ] **Step 3: Add job-level `concurrency: {group: release-please, cancel-in-progress: false}`.**
- [ ] **Step 4: Run the harness; all checks pass.**
- [ ] **Step 5: Commit** `ci: auto-merge the release PR and keep it up to date`

### Task 2: Force a release version

**Files:**
- Modify: `.github/workflows/release.yml` (`on.workflow_dispatch`, new `force` job, `publish.if`)
- Modify: `README.md` only if it documents releasing

**Interfaces:**
- Produces: input `release-as` (string, optional); job `force` with a step named `Push the forced version`.

- [ ] **Step 1: Write the harness checks and see them fail.** In a scratch repo with a local bare remote, manifest at `2.9.0`, tag `UpdownDotnet-v3.0.0`:
  - refused, remote unchanged: `1.2`, `v2.10.0`, `2.10.0\nfoo`, `2.9.0`, `2.8.0`, `3.0.0`
  - `2.10.0`: remote `main` gains one empty commit, subject `chore: release 2.10.0`, body `Release-As: 2.10.0`
- [ ] **Step 2: Add the input and the `force` job** (`if: github.event_name == 'workflow_dispatch' && inputs.release-as != ''`; checkout `ref: main`, `fetch-depth: 0`, `token:` the release credential). Version must match `^[0-9]+\.[0-9]+\.[0-9]+$` (stable only); compare with `sort -V`.
- [ ] **Step 3: Limit `publish`'s dispatch branch to `inputs.release-as == ''`.**
- [ ] **Step 4: Run the harness; all checks pass.**
- [ ] **Step 5: Commit** `ci: add a manual forced release version`

### Task 3: PR title check

**Files:**
- Create: `.github/workflows/pr-title.yml`

**Interfaces:**
- Produces: job `pr-title`, name `PR title`; a step named `Check the pull request title` reading `PR_TITLE`.

- [ ] **Step 1: Write the harness checks and see them fail.**
  - accepted: `fix: x`, `feat(api)!: x`, `ci(deps): Bump the github-actions group`, `chore(main): release UpdownDotnet 2.2.5`
  - refused: `Update README`, `Fix: x`, `fix:x`, `fix(): x`, `` $(touch pwned): x `` (and no file `pwned` appears)
- [ ] **Step 2: Create the workflow** (`pull_request` types `opened, edited, synchronize, reopened`; `permissions: {}`; no checkout). The human partner writes the title rule itself: which types are allowed and how strict the shape is.
- [ ] **Step 3: Run the harness; all checks pass.**
- [ ] **Step 4: Commit** `ci: check that PR titles are conventional commits`
