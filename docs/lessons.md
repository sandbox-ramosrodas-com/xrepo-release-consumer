# Lessons learned

## 1. Native auto-merge ignores a ruleset bypass
An actor that is exempt from the approval rule (`bypass_mode: pull_request`) can merge **explicitly**
without an approval. GitHub's **auto-merge**, though, waits until every requirement is met for everyone, so
it waits forever. Use an explicit merge by the exempt actor (`bot-merge.yml`, REST `PUT /pulls/{n}/merge` with `sha`).
With 0 required approvals, auto-merge works, but then human PRs need no review either.

## 2. `gh pr merge` refuses `BLOCKED` PRs on the client side
Even for a bypass actor, `gh pr merge` stops with "base branch policy prohibits the merge … add --admin".
The REST merge API lets the server decide, so the bypass applies and `main-checks` is still enforced.

## 3. PRs made with `GITHUB_TOKEN` don't trigger workflows
That's why the bot uses a GitHub App token. Otherwise `ci` never runs and the PR can never pass its required checks.

## 4. Re-running a check replays the old commits
A re-run uses the same SHA and merge preview as the original event. If `main` changed (e.g. a fix),
re-running still tests the old base. Push a fresh commit to the branch instead (`bump-from-a` rebuilds bot branches from `main`).

## 5. Race: an older bump PR merges after a newer branch was cut
The newer PR then conflicts and never merges. Fix: close superseded PRs **first** (tolerating "already
merged"), then fetch `main` and build or rebuild the branch.

## 6. Disabling rulesets releases pending auto-merges
During break-glass, any PR with auto-merge enabled merges immediately. Check first, or disable only
the rule you need (`merge-own-pr.sh` disables only `main-review`).

## 7. A ruleset bypass for an app needs the app installed
Before installation, GitHub answers 422 "integration must be part of the ruleset source or owner organization".

## 8. Pin required checks to an app
`required_status_checks` with `integration_id: 15368` (GitHub Actions) means a status called `guard` posted by
some other token doesn't count.

## 9. B should depend on what A releases
`guard` alone only proves a release is real. To catch a release that **breaks** B, B needs a check that looks
at the released version (or content), like the `compat.txt` major-version test.

## 10. Free plan vs Enterprise
On GitHub Free, rulesets and required checks work only for **public** repos. On Enterprise, the same setup works for private
repos. Rulesets can also be defined at the **org level** for many repos, and `CODEOWNERS` can use teams.

## 11. Rollbacks: keep "only the bot writes the pin", add a person's approval and a hold
Letting people edit the pin would weaken the main guarantee. Instead, a person *requests* a rollback (`rollback_to`), the
bot performs it with the same release verification, and a person *approves* it. Without a **hold**, the
next bump would immediately undo the rollback. Deleting the hold is the explicit, reviewed "resume".

## 12. Work from scratch clones for automation
A working copy may be on someone's feature branch. Deploy scripts should clone fresh rather than reuse it.
