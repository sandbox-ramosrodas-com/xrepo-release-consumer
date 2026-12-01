# Operations runbook

```bash
A=sandbox-ramosrodas-com/xrepo-release-source
B=sandbox-ramosrodas-com/xrepo-release-consumer
```
Scripts live in the demo workspace (`dispatch-repos/scripts`).

## Set up from scratch
```bash
scripts/setup.sh                       # create both public repos, seed them, merge settings, ruleset main-checks
python3 -I scripts/manifest-server.py & # localhost:8765 (VS Code: forward the port)
scripts/register-app.sh apps/updater-manifest.json $B UPDATER   # writes the form
scripts/register-app.sh apps/sender-manifest.json  $A SENDER
#   open http://localhost:8765/, register each app (one click each); the server captures the codes, then:
scripts/register-app.sh apps/updater-manifest.json $B UPDATER "$(cat log/.register-UPDATER.code)"
scripts/register-app.sh apps/sender-manifest.json  $A SENDER  "$(cat log/.register-SENDER.code)"
#   install BOTH apps on xrepo-release-consumer only (the links are printed)
scripts/app-rulesets.sh                # main-review (app bypass) + bump-branches
```

## Release A
```bash
scripts/bump-a.sh 2.1.0                # or edit VERSION through a PR in A
gh run watch -R $A                     # release.yml
gh pr list -R $B --state all -L 3      # the bot PR, merged by bot-merge once checks pass
```

## Roll back to an older version
```bash
gh workflow run bump-from-a.yml -R $B -f rollback_to=2.5.0 -f "rollback_reason=3.0.0 regression"
```
Browser: Actions → **bump-from-a** → Run workflow → `rollback_to`. The version must be an existing A release, older than the current pin.
1. The bot opens `rollback/repo-a-vX.Y.Z` (version file + `upstream/repo-a.hold`).
2. **A person approves and merges it.** It's authored by the bot, so the code owner can approve. Don't use `merge-own-pr.sh`, because that skips the approval.
3. Automatic bumps are now **paused**. `bump-from-a` logs "On hold (held_version=…)".

**Resume:** open a normal PR that **deletes** `upstream/repo-a.hold` and get it reviewed (code owners). Then run
`gh workflow run bump-from-a.yml -R $B` (or wait for :17). It bumps to A's latest release.
Don't hand-edit `upstream/repo-a.version` or the hold file: `guard` refuses both.

## Merge your own PR (solo sandbox)
GitHub never lets authors approve their own PRs. With only one org member, use:
```bash
scripts/merge-own-pr.sh <pr-number>
```
It requires green checks, refuses if another PR has auto-merge on, disables **only** `main-review`, merges,
and re-enables it. With a team, ask a reviewer instead. On Enterprise, use a team in `CODEOWNERS`.

## A bot PR is stuck because a check fails
1. Read the failing check (e.g. `lint`: compatibility).
2. Fix the cause through a **normal PR** (e.g. raise `supported_major` in `src/compat.txt`) and merge it.
3. Refresh the bot branch from the new `main`:
   ```bash
   gh workflow run bump-from-a.yml -R $B    # or wait for the hourly :17 run
   ```
   It logs "Branch … is behind main; rebuilding it from main". The fresh `ci` passes, and `bot-merge` merges it.

Don't re-run the old `ci` run (it replays the original commits) or click "Update branch" (people can't update `bump/**`).

## Change B's workflows
Normal path: a PR touching `.github/`. `CODEOWNERS` routes it to the owners, then 1 approval, then merge.

Break-glass (no reviewer available). Pushing directly needs **both** main rulesets off:
```bash
# 1. no open PR may have auto-merge on: disabling the rules would merge it instantly
gh pr list -R $B --state open --json number,autoMergeRequest -q '.[]|select(.autoMergeRequest!=null)|.number'
ids=$(gh api repos/$B/rulesets --jq '.[]|select(.name=="main-checks" or .name=="main-review")|.id')
for i in $ids; do gh api -X PUT repos/$B/rulesets/$i -f enforcement=disabled; done
git push origin main
for i in $ids; do gh api -X PUT repos/$B/rulesets/$i -f enforcement=active; done
```
Prefer `merge-own-pr.sh` on a PR: it keeps `main-checks` active.
Push from a **fresh scratch clone**, not from a working copy that may be on someone's feature branch.

## Inspect
```bash
gh api repos/$B/rulesets --jq '.[]|"\(.name): \(.enforcement)"'
gh api repos/$B/rules/branches/main --jq '.[]|"\(.type) <- ruleset \(.ruleset_id)"'
gh run list -R $B -L 10
```

## Clean up
```bash
scripts/cleanup.sh   # deletes both repos; prints the app settings URLs (deleting an app is browser-only)
```
