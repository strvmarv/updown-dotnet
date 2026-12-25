# Hands-off releases

## Intent
Port the core of total-recall's release automation so that a releasable commit on
`main` reaches NuGet without a manual merge of the release PR.

## Goals
- The release PR merges itself once the required checks pass.
- The release PR branch is kept up to date with `main`, which the `main` ruleset requires.
- A manual run can force the next version.
- A PR title that is not a Conventional Commit is reported on the PR.

## Non-goals
- A separate tagging workflow, tag-after-CI or annotated tag messages.
- Node scripts or a test harness for the workflows.
- Changing rulesets or repository settings.
- Auto-merging Dependabot PRs.

## Approaches
1. **Hands-off core (chosen).** Auto-merge, branch update, forced version and title
   check, all in workflow YAML.
2. **Auto-merge only.** Smallest, but no forced version or title check.
3. **Full port.** Matches total-recall, but its tagging machinery serves a
   tag-triggered multi-platform build that this library does not have.

## Design
- `release.yml`, `release-please` job: after release-please, find the open release
  PR, update its branch and switch on `gh pr merge --auto --squash`, using
  `RELEASE_PLEASE_TOKEN`. This runs on every push to `main`, because release-please
  may leave the PR untouched after a non-releasing commit. A concurrency group
  keeps two runs from overlapping.
- `release.yml`, `workflow_dispatch`: optional `release-as` input. When set, check
  that it is a valid version, above the current one and not already tagged, then push
  an empty commit with a `Release-As:` footer to `main`. That push opens the release
  PR. `publish` does not run for this dispatch.
- A dispatch without `release-as` still republishes, as it does today.
- `pr-title.yml`: checks the title against `type(scope)!: subject`. It is not a
  required check unless added to the ruleset by hand.

## Behavior to know
- A merged `src/` Dependabot PR (`fix(deps)`) publishes a patch release with no
  further click.
- Tag and GitHub release are still created before `publish` runs its tests.

## Verification
`actionlint` on the workflows and local runs of the shell checks. Auto-merge and the
forced version can only be proven by a real run after merge.

## Left to the builder
Exact shell, step names and the list of allowed title types.
