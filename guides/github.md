# GitHub, pre-commit, and pre-PR checks

**Default:** one clear change on the intended branch. Before editing, inspect the current status and avoid overwriting unrelated work or a moving branch. Don’t impose a branching model on every repo.

## Before a commit

- Read the repo’s instructions and documented commands. Run the existing formatter, lint or focused tests appropriate to the change. If the repo has hooks, use them; don’t silently bypass them or install new ones by default.
- Inspect the diff for unrelated files, secrets, generated noise and accidental lockfile changes. Keep the commit message about what changed.

## Before asking for review

- Follow that repo’s broader checks. For UI changes, verify the actual flow in a browser. Say what was tested, on which commit, and what you could not test.
- Distinguish local passes, hosted CI, independent review, a preview, and actual production verification. If the branch head changes, don’t treat old checks as new ones.
- A review-ready branch is not authorization to merge or release. Follow the repository’s gates and the owner’s approval decisions. Don’t weaken a check to get a green badge.

**Not decided here:** mandatory hooks or one global pre-commit tool. Record those only for repos that have chosen them.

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
