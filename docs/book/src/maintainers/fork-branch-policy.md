# Fork Branch Policy

How `Losmli010/ant-colony` tracks `zeroclaw-labs/zeroclaw` while keeping its own history on `master`. For this fork it replaces the branch-protection and merge-queue contract in [PR workflow](./pr-workflow.md). The upstream documents still describe how contributions land upstream.

## Branch Roles

| Branch | Role | Written by |
| --- | --- | --- |
| `sync` | Read-only mirror of upstream `master` | The sync procedure, fast-forward only |
| `master` | Default branch and the only pull request target | Pull requests from task branches |
| `feat/*`, `fix/*`, `ci/*`, and similar | Task branches, one per unit of work | Their author |
| `sync-stage/*` | Short-lived pointer at an older `sync` commit, used to merge upstream in stages | The staged-merge procedure; deleted on merge |

Nobody commits to `master` or `sync`. Work starts on a task branch cut from `origin/master` and lands through a pull request.

## Protection

Each protected branch has two rulesets. The history lock has no bypass list, so not even an administrator can force-push or delete the branch. The second ruleset carries the bypass that the one legitimate writer needs.

| Ruleset | Branch | Rules | Bypass |
| --- | --- | --- | --- |
| history lock | `sync`, `master` | Block deletion, block non-fast-forward pushes | None |
| sync-only | `sync` | Pull request with one approving review, merge commits only | Repository admin, always, for the fast-forward sync push |
| PR-only | `master` | Pull request, resolved conversations, merge commits only, required check `Fork CI Gate` | Repository admin, pull requests only |

The pull-requests-only bypass on `master` lets an administrator merge a pull request that does not yet meet the requirements, but never push to the branch. Repository settings disable squash and rebase merging as a second lock behind the merge-method rule.

Code-owner review stays off: `.github/CODEOWNERS` names upstream maintainers who have no role in this fork.

## Upstream Sync

1. Move the mirror:

   ```bash
   git fetch upstream master
   git push origin upstream/master:refs/heads/sync
   ```

   Never force-push. If the push is not a fast-forward, stop and find out why instead of working around the history lock.

1. Merge into `master` with a merge-commit pull request, either all of `sync` or one stage of it:

   ```bash
   gh pr create --base master --head sync
   gh pr merge --merge
   ```

1. When the merge conflicts, cut a task branch from `master`, merge `origin/sync` into it, resolve there, and open the pull request from that branch.

Upstream `master` is linear, so merging `sync` up to any commit makes that commit the merge base. The next merge applies only what came after it.

### Staged Merges

To take upstream only up to a boundary, for example the last release before a major version, point a short-lived branch at that commit and merge it first. Any `sync` commit works as a boundary. Release tags are not copied to forks, so fetch them into the clone before using one:

```bash
git fetch upstream master --tags
git push origin refs/tags/v0.9.7:refs/heads/sync-stage/pre-1.0
gh pr create --base master --head sync-stage/pre-1.0
gh pr merge --merge
```

The selection is always a prefix: everything older than the boundary comes with it.

- To exclude one commit in the middle, merge the prefix and revert that commit on `master` through a task-branch pull request. Do not skip it.
- Cherry-picking a single upstream fix onto a task branch is an exception, not the rule. The next staged merge meets the same commit again. An unchanged cherry-pick usually merges cleanly; an edited one needs a manual resolution.
- `Fork Sync State` runs after every push to `master`. It reports how many `sync` commits are still unmerged and fails when a pull request whose head was part of the `sync` history landed without a merge commit.

### Recovering From a Squash-Merged Stage

A squash merge collapses the stage into one commit on `master`, so the merge base does not advance and the next stage tries to apply the same range again. Revert the squash commit through a task-branch pull request, then redo the staged merge with `gh pr merge --merge`.

## CI On This Fork

The upstream quality gate runs on Blacksmith runner labels that do not exist in this fork, so its jobs queue until they time out. The upstream workflows that depend on those runners, deploy upstream artifacts, or run scheduled scans are disabled in the fork's Actions settings. Their files stay unchanged so that upstream merges do not conflict. [Fork CI](https://github.com/Losmli010/ant-colony/blob/master/.github/workflows/fork-ci.yml) runs on GitHub-hosted runners and reuses the checked-in lint and docs scripts:

- `Fork CI Gate` runs on every pull request: the base-branch policy, `cargo fmt`, the three docs gates, workspace Clippy, and the comment hygiene gate. It is the required check on `master`.
- `Fork Sync State` runs on every push to `master`.

Known gaps: no merge queue, no `CI Required Gate`, no test job, and no Docker image build. Run `./dev/ci.sh all` before opening a pull request that changes behavior, and `./dev/ci.sh docker-smoke` when a change touches container inputs.

## Hazards

- GitHub's **Sync fork** button and `gh repo sync` work on the same-named branch. On this fork's `master` they would pull upstream `master` in directly, bypassing `sync`. Once `master` diverges, the only option they offer is to discard commits, which the history lock rejects. Use the sync procedure above.
- Pushing a `v*` tag runs the upstream release workflows unless they are disabled. Cut fork releases only after confirming that the release workflows stay disabled.

## Local Setup

A fresh clone fetches only `master` by default and has no `upstream` remote:

```bash
git config remote.origin.fetch '+refs/heads/*:refs/remotes/origin/*'
git fetch origin
git remote add upstream https://github.com/zeroclaw-labs/zeroclaw.git
git fetch upstream master
```
