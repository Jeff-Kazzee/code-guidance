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
