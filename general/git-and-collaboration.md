# Git and Collaboration
Branch, commit, and pull request conventions that apply across the board.

# Contents
- [Repositories](#repositories)
- [Branches](#branches)
- [Commits](#commits)
- [Pull Requests](#pull-requests)

# Repositories
**Do**
- Look for an existing repo before creating a new one.
- Name a new repo so someone searching for it later can actually find it.
- Give every repo a genuinely useful README, and a code-ownership file naming the responsible team where the platform supports one.
- Turn on branch protection (required reviews before merging to the default branch) everywhere.

**Don't**
- Create a new repo for the sake of a slightly tidier fit. Repo sprawl costs more in the long run.

# Branches
**Do**
- Prefix every branch with its ticket key: `DE-142-add-idempotency-key`, `DI-7-fix-lockfile-drift`.
- Otherwise use `kebab-case`, and name it for the change, not the ticket's category.

**Don't**
- Guess a ticket key. If a branch is missing one, flag it and ask for the right one.

# Commits
**Do**
- Keep commits small and incremental.
- Explain why in the message, not what. The diff already shows what changed.
- Write commits with `git blame` in mind: a future reader should be able to tell why a line is there.

# Pull Requests
**Do**
- Keep PRs as small as possible, with each PR addressing a single ticket whenever practical.
- Name the PR after the ticket it addresses, with the ticket number in the title itself, for example `DE-2095: add idempotency key to charge handler`. PR lists and notification emails show the title, not the branch name.
- Run the project's lint and test commands locally before pushing, and stop at the first failure rather than pushing broken work.
- Describe the PR with a consistent template: what changed, how it was tested or validated, and anything deliberately left out of scope. See the `raise-dataform-pr` skill in the `data-skills` repo for a worked example of this structure.
- Make sure the PR passes review and any required checks before merging.
- Leave the default branch in a consistent, working state.

**Don't**
- Make sweeping style changes to code the PR otherwise doesn't touch, unless that's specifically what the PR/branch is for.
- Force-push a branch that's already been pushed with a bare `--force`. Use `--force-with-lease` instead, so you don't silently overwrite someone else's work.
