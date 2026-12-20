# GitHub, pre-commit, and pre-PR checks

**Default:** one clear change on the intended branch. Before editing, inspect the current status and avoid overwriting unrelated work or a moving branch. Don’t impose a branching model on every repo.

## Plan the branch before creating it

- Start by checking for an existing branch or worktree for the same task. Reuse it if it is the right one, and coordinate with its owner instead of creating a duplicate.
- Put the owner, task or PR link, base branch, purpose, and exit condition in the task record. Give the branch an expected close date or a next review date. Most task branches live only until the work merges, is abandoned, or is superseded.
- At closeout, report the branch as removed, already absent, or retained with a reason and a next review date. If work is abandoned, preserve any unique commits or uncommitted changes and get approval before cleanup. Age is a cue to review, not permission to delete.
- Long-lived development, release, and protected branches are explicit exceptions. Document why they exist and who owns them. Do not clean them up as task branches.

## Before a commit

- Read the repo’s instructions and documented commands. Run the existing formatter, lint or focused tests appropriate to the change. If the repo has hooks, use them; don’t silently bypass them or install new ones by default.
- Inspect the diff for unrelated files, secrets, generated noise and accidental lockfile changes. Keep the commit message about what changed.

## Before asking for review

- Follow that repo’s broader checks. For UI changes, verify the actual flow in a browser. Say what was tested, on which commit, and what you could not test.
- Distinguish local passes, hosted CI, independent review, a preview, and actual production verification. If the branch head changes, don’t treat old checks as new ones.
- A review-ready branch is not authorization to merge or release. Follow the repository’s gates and the owner’s approval decisions. Don’t weaken a check to get a green badge.

**Not decided here:** mandatory hooks or one global pre-commit tool. Record those only for repos that have chosen them.

## Verify independently before calling it done

- For behavior changes, use a fresh verifier who did not implement the change. A teammate or a separate agent session can verify it. Use the repo’s existing verification skill and review gates rather than adding a second workflow.
- Give the verifier the intended outcome, acceptance checks, and exact commit to review. Have them exercise the real user flow when possible, not just reread the implementer’s report.
- Record what the verifier ran and observed, with the commit and a pass, fail, or blocked verdict. Separate simulated, browser, hardware, and production evidence. Say what remains unverified, and recheck affected behavior if the commit changes.

## After a merge

- **Verify what landed.** Record the merged PR, its reviewed head, destination, and resulting commit. For squash or rebase merges, use the forge’s merged record rather than assuming the original commits are ancestors of the destination.
- **Check before cleaning up.** Check the exact remote ref first; GitHub may already have removed it. If it still exists, check for new commits, open or stacked PRs, another owner, and local worktrees or uncommitted changes. Keep the branch if anything is unclear. A merged release branch and an earlier worktree with unrelated drafts are separate things.
- **Clean up only the disposable branch.** Get authorization for the exact branch. Use a conditional remote deletion that fails if the tip moves; if that isn’t available, leave it. Never force-delete a branch or remove a local worktree as part of routine closeout.
- **Close verification separately.** Record any pending rollout and who owns the production check. A merged PR is not proof that the site is live.

Use the [GitHub Flow skill](https://github.com/Jeff-Kazzee/github-skills/tree/main/github-flow) for the step-by-step cleanup checks.

## Companion skills

[GitHub Skills](https://github.com/Jeff-Kazzee/github-skills) is the companion repo for skills an agent can load. This guide explains Jeff’s preferences and review expectations; the skill repo supplies task-specific workflows. Follow the target repo’s instructions if they differ.

### Which skill to open

| When | Use |
| --- | --- |
| Choose the branch or release path | [GitHub Flow](https://github.com/Jeff-Kazzee/github-skills/tree/main/github-flow) for a single-main repo; [Git Flow](https://github.com/Jeff-Kazzee/github-skills/tree/main/git-flow) only where the repo has a promotion model. |
| Write the commit | [Commit](https://github.com/Jeff-Kazzee/github-skills/tree/main/commit). Keep one logical change and explain why. |
| Prepare a PR | [PR Template](https://github.com/Jeff-Kazzee/github-skills/tree/main/pr-template). Show the before and after, proof, testing gaps, and risk. Follow the repository’s template if it differs. |
| Choose review depth | [Review Gate](https://github.com/Jeff-Kazzee/github-skills/tree/main/review-gate). Review the exact head; keep required human decisions with the owner. |
| Resolve review and CI | [Babysit PR](https://github.com/Jeff-Kazzee/github-skills/tree/main/babysit-pr) and [Review Comments](https://github.com/Jeff-Kazzee/github-skills/tree/main/review-comments). Keep verification tied to the current commit. |
| File an issue or prepare a release | [Issues and Releases](https://github.com/Jeff-Kazzee/github-skills/tree/main/issues-and-releases). Preparing text and publishing it are separate steps. |

### Jeff’s review preferences

- Prefer a narrow PR that can be explained and reverted on its own. Keep unrelated drafts out of both the proposed diff and the built release. If only the final build is clean, the PR still isn’t clean.
- Draft the exact PR or public comment for review when the project requires it. A draft isn’t permission to post; a passing check isn’t permission to merge or deploy.
- Let the target repo decide its branching model, required checks and hook setup. Don’t apply a workflow just because the matching skill exists.
