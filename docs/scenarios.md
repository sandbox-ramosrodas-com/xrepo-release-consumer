# Scenarios

Every scenario below was run against the sandbox on 2026-12-01. Shorthand:

```bash
A=sandbox-ramosrodas-com/xrepo-release-source
B=sandbox-ramosrodas-com/xrepo-release-consumer
```

`scripts/…` refers to the helper scripts in the demo's local workspace (`dispatch-repos/scripts`).
`bump-a.sh X.Y.Z` writes `VERSION` to A's `main`. It refuses a version that isn't newer than A's latest
release; `ALLOW_ANY=1` overrides that for negative tests.

There were two phases:
- **Strict mode** (scenarios 1–7): only the bot could ever change `main` (0 approvals, a single ruleset `main`, check `validate`).
- **Busy-repo mode** (scenarios 8–16): the current setup described in [architecture.md](architecture.md).

| # | Scenario | Outcome |
|---|---|---|
| 1 | Happy path: release in A, merged bump in B | ✅ |
| 2 | Re-running the bump changes nothing | ✅ |
| 3 | Admin pushes directly to `main` | ✅ rejected |
| 4 | A person creates a `bump/**` branch | ✅ rejected |
| 5 | A person's PR changes the pinned version | ✅ blocked |
| 6 | Invalid `VERSION` in A | ✅ no release, no signal |
| 7 | Releases in quick succession (race) | ⚠️ found 2 races, fixed, ✅ retested |
| 8 | Native auto-merge with an approval bypass | ❌ doesn't merge. Led to `bot-merge.yml` |
| 9 | Bot merges without review (hands-off) | ✅ |
| 10 | Regular team PR | ✅ checks, then waits for approval |
| 11 | Break-glass releases pending auto-merges | ⚠️ lesson |
| 12 | Someone else releases A at the same time | ⚠️ found, `bump-a.sh` hardened |
| 13 | **Valid change in A breaks a check in B** | ✅ not merged |
| 14 | Recovery after fixing the check | ✅ (re-run ❌, rebuild ✅) |
| 15 | Merging your own PR in a solo sandbox | ✅ `merge-own-pr.sh` |
| 16 | Registering the apps from VS Code | ✅ `manifest-server.py` |

---

## 1. Happy path: release in A, merged bump in B
**Run:** `scripts/bump-a.sh 1.0.1`

**Expect:** A releases `v1.0.1` and signals B. B opens `bump/repo-a-v1.0.1` as the bot, checks pass, the PR merges, and the branch is deleted.

**Observed:** A run 46712705566 released v1.0.1. B PR #1 was opened by `xrepo-updater-a789b7[bot]` and merged by the app at 18:17:00Z. `main` reads `1.0.1`.

## 2. Re-running the bump changes nothing
**Run:** `gh workflow run bump-from-a.yml -R $B`

**Expect:** no PR.

**Observed:** "Already up to date (1.0.1 >= 1.0.1)".

## 3. Admin pushes directly to `main`
**Run:** commit something and `git push origin main` (as an org owner)

**Expect:** rejected.

**Observed:** `GH013: Repository rule violations … Changes must be made through a pull request.`
Busy-repo mode rejects it the same way (`main-checks` + `main-review`).

## 4. A person creates a `bump/**` branch
**Run:** `git push origin HEAD:refs/heads/bump/repo-a-v9.9.9`

**Expect:** rejected (only the updater app may create or update `bump/**`).

**Observed:** `GH013 … Cannot create ref due to creations being restricted.` The bot's own pushes log
`Bypassed rule violations … creations being restricted`, which shows the app, and only the app, gets past this rule.

## 5. A person's PR changes the pinned version
**Run:** open a PR from a normal branch that edits `upstream/repo-a.version`

**Expect:** the check fails and it can't be merged, even with `--admin`.

**Observed:**
- Strict mode, PR #2: `validate` failed with "PR author 'eliasramos610' is not xrepo-updater-a789b7[bot]". `gh pr merge --admin` was refused: "Required status check validate is failing".
- Busy-repo mode, PR #15: `guard` failed with "only xrepo-updater-a789b7[bot] may change upstream/repo-a.version".

## 6. Invalid `VERSION` in A
**Run:** `ALLOW_ANY=1 scripts/bump-a.sh v2-beta`

**Expect:** `release.yml` fails, no release, no signal to B.

**Observed:** "VERSION 'v2-beta' is not MAJOR.MINOR.PATCH". The latest release was unchanged.

## 7. Releases in quick succession (race)
**Run:** `scripts/bump-a.sh 1.0.2; scripts/bump-a.sh 1.0.3` (and later three in a row)

**Expect:** only the newest version ends up on `main`, with no stuck PRs.

**Observed, round 1:** PR #4 (1.0.3) was cut from `main` before #3 (1.0.2) merged. It became **CONFLICTING**, and auto-merge waited forever.
**Fix 1:** if the bump branch isn't on top of the current `main`, rebuild it from `main` and force-push.

**Observed, round 2 (1.0.4, 1.0.5):** a run tried to close #5 a moment after it merged. The error aborted the run, and #6 conflicted again.
**Fix 2:** close superseded PRs **first** (tolerating "already merged"), *then* fetch `main` and build the branch.

**Observed, round 3 (1.0.6, 1.0.7, 1.0.8, no manual re-runs):** all runs green, PRs #7–#9 merged, `main` reads `1.0.8`.

## 8. Native auto-merge with an approval bypass (busy-repo mode)
**Setup:** `main-review` requires 1 approval and the updater app is its only bypass actor. `bump-from-a` enabled `gh pr merge --auto`.

**Run:** `scripts/bump-a.sh 1.0.11`

**Expect (hoped):** auto-merge merges the bot PR without an approval.

**Observed:** PR #12 had `guard` ✅ and `lint` ✅, but stayed `BLOCKED` / `REVIEW_REQUIRED`. **Native auto-merge doesn't apply the bypass.**
**Change:** added `bot-merge.yml`, which merges explicitly as the app. The first attempt used `gh pr merge`, which
refused on the client side ("base branch policy prohibits the merge … add --admin"). It now uses the REST merge API with `sha`.
Auto-merge was removed from `bump-from-a`.

## 9. Bot merges without review (hands-off)
**Run:** `scripts/bump-a.sh 1.0.13`

**Expect:** the bot PR merges with 0 reviews while all rulesets are active.

**Observed:** PR #13 (1.0.12) and PR #16 (1.0.13) were merged by `xrepo-updater-a789b7[bot]`, `reviews: 0`, `reviewDecision: REVIEW_REQUIRED`, with no manual re-runs.

## 10. Regular team PR
**Run:** open a PR that only changes `src/app.txt`

**Expect:** `guard` and `lint` pass, and the PR waits for 1 approval.

**Observed:** PR #14 passed both checks. The only blocker was "At least 1 approving review is required by reviewers with write access" (`--admin` was refused too). With a second person approving, it merges normally.

## 11. Break-glass releases pending auto-merges
**What happened:** while `main-checks` and `main-review` were briefly disabled to push a workflow change, bot PR #12
still had auto-merge enabled. GitHub merged it **instantly** during that window.

**Takeaway:** before disabling rulesets, make sure no open PR has auto-merge on. `scripts/merge-own-pr.sh` refuses to proceed if one does.

## 12. Someone else releases A at the same time
**What happened:** while tests ran, three PRs merged in A (`feat/new_version`, releases 1.0.9 and 1.0.10).
`bump-a.sh 1.0.9` then failed correctly ("release exists"), but it had already written an older `VERSION` to A's `main`.

**Fix:** `bump-a.sh` now refuses a version that isn't newer than A's latest release.

## 13. Valid change in A breaks a check in B
**Setup:** `src/compat.txt` contains `supported_major=1`. A `lint` step fails if the pinned major is greater than `supported_major`.

**Run:** `scripts/bump-a.sh 2.0.0`

**Expect:** A passes its checks and releases. B opens the bot PR, but a check fails, so nothing merges.

**Observed:**
| Step | Result |
|---|---|
| A `release.yml` | ✅ v2.0.0 released, B signalled |
| B `bump-from-a` | ✅ PR #20 `bump/repo-a-v2.0.0` |
| `guard` | ✅ pass |
| `lint` | ❌ "repo-a 2.0.0 is major 2, but src/compat.txt supports up to major 1" |
| `bot-merge` | skipped (`ci` concluded `failure`) |
| Result | PR #20 OPEN / BLOCKED, `main` still `1.0.15` |

## 14. Recovery after fixing the check
**Run:**
1. A normal PR sets `supported_major=2` (PR #21, merged with `merge-own-pr.sh`).
2. Then bring the bot branch up to date: `gh workflow run bump-from-a.yml -R $B` (or wait for the hourly :17 run).

**Observed:**
- Re-running `ci` on PR #20 **still failed**. It tested merge commit `f8bc05e` = bot branch + **old main `4684be4`** (compat=1). Re-runs replay the original commits, and the bot branch predates the fix.
- `bump-from-a` reported "Branch bump/repo-a-v2.0.0 is behind main; rebuilding it from main". The fresh `ci` tested branch + main `0d2d6a3` and passed. PR #20 was merged by the bot with 0 reviews, and `main` reads `2.0.0`.

**Don't** re-run `ci` or click "Update branch". The `bump-branches` ruleset blocks people from updating bot branches.

## 15. Merging your own PR in a solo sandbox
The org has one member, and GitHub never lets an author approve their own PR.

**Run:** `scripts/merge-own-pr.sh <pr>`

It requires all checks to be green, refuses if another PR has auto-merge on, disables **only** `main-review`,
merges, and re-enables it (even if a step fails). `main-checks` stays active.

**Observed:** the script refused bot PR #20 while `lint` was failing. PRs #18 and #21 were merged with it.
See [operations.md](operations.md#merge-your-own-pr-solo-sandbox).

## 16. Registering the apps from VS Code
**Problem:** Claude Code ran inside VS Code. `xdg-open` couldn't open a browser, and a local HTML path doesn't open on the user's machine.

**Solution:** `scripts/manifest-server.py` listens on `localhost:8765`, and VS Code forwards the port. It serves the manifest forms and
catches GitHub's redirect `?code=…&state=…`. Then `register-app.sh … <redirect>` swaps the code for the app's credentials.
The private key is piped straight into `gh secret set` and never touches disk.

Also observed: a ruleset bypass for an app is rejected with HTTP 422 ("integration must be part of … organization")
until the app is **installed**.

---

## Open item
Trigger `bump-from-a` on every push to `main` as well. Then fixing a failing check (scenario 14) would refresh
and merge the bot PR automatically, without the manual dispatch or the hourly wait.
