# Architecture

## Components
| Where | File | Role |
|---|---|---|
| A | `VERSION` | The version to release (`X.Y.Z`) |
| A | `.github/workflows/release.yml` | On a push to `main` that changes `VERSION`: validate it, build `repo-a-<v>.tar.gz` + `.sha256`, publish release `v<v>`, then signal B |
| B | `upstream/repo-a.version` | The pinned version of A. **Only the updater app may change it** |
| B | `upstream/repo-a.hold` | Exists only after a manual rollback. Pauses automatic bumps. People may only **delete** it (reviewed) to resume |
| B | `src/` | Regular team content (`app.txt`, `compat.txt`) |
| B | `.github/workflows/bump-from-a.yml` | Opens the bump PR as the updater app. With `rollback_to=X.Y.Z` (manual dispatch by a person) it opens a rollback PR instead |
| B | `.github/workflows/ci.yml` | Required checks `guard` and `lint` |
| B | `.github/workflows/bot-merge.yml` | Merges a bump PR as the updater app once `ci` passes |
| B | `.github/CODEOWNERS` | `.github/` and the version file need the owners' review |

## The two GitHub Apps (least privilege)
| App | Installed on | Permissions | Key stored in | Can't |
|---|---|---|---|---|
| `xrepo-sender-56ae48` | B only | Actions: write | A secret `SENDER_APP_PRIVATE_KEY` (+ vars `SENDER_APP_ID`, `SENDER_APP_CLIENT_ID`) | Push code, open PRs |
| `xrepo-updater-a789b7` | B only | Contents: write, Pull requests: write | B secret `UPDATER_APP_PRIVATE_KEY` (+ vars `UPDATER_APP_ID`, `UPDATER_APP_SLUG`, `UPDATER_APP_CLIENT_ID`) | Change workflows (no `workflows` permission), administer the repo |

Neither app has a webhook. Workflows pin actions to commit SHAs, and inputs reach shell steps only through `env:`.

### Why not `GITHUB_TOKEN`
`GITHUB_TOKEN` can't act on another repo, and **events it creates don't trigger workflows**. A PR opened
with it would never run `ci.yml`, so it could never pass the required checks.

### Token exchange (what `actions/create-github-app-token` does)
1. Load the app's private key (secret) and client ID (variable).
2. Sign a short-lived **JWT** (RS256, about 10 minutes): "I am app N".
3. Find the app's **installation** for the target repo.
4. `POST /app/installations/{id}/access_tokens` with `repositories` + `permissions`. The token is **narrowed**
   to one repo and the minimum permissions, and lasts 1 hour.
5. Revoke the token when the job ends.

### B doesn't trust the signal
The dispatch from A is only a "wake up". `bump-from-a` reads **A's latest release itself**, downloads the
tarball, checks its sha256, and compares the `VERSION` inside it with the tag. A compromised sender can't
inject a version.

## Enforcement in B
### Rulesets
| Ruleset | Rules | Who can skip it |
|---|---|---|
| `main-checks` | Required checks `guard` + `lint` (pinned to the GitHub Actions app, id 15368, so a fake status from another token doesn't count). No force-push, no deletion | **Nobody**, not admins and not the app |
| `main-review` | PR required, 1 approval, code-owner review, squash only | **Only the updater app**, and only when merging a PR (`bypass_mode: pull_request`, never a direct push) |
| `bump-branches` (`refs/heads/bump/**`, `refs/heads/rollback/**`) | Restrict creation and update | Only the updater app |

### `guard` (required)
| PR author | Rule |
|---|---|
| Anyone except the updater bot | Passes, **unless** the PR touches `upstream/repo-a.version`, changes the hold file in any way other than **deleting** it, or uses a `bump/*` or `rollback/*` branch |
| Updater bot, `bump/repo-a-vX.Y.Z` | Changes **only** the version file, newer than `main`, **no hold** on `main`, and release `vX.Y.Z` exists in A with a valid checksum and matching `VERSION` |
| Updater bot, `rollback/repo-a-vX.Y.Z` | Changes exactly the version file + the hold file, **older** than `main`, hold contains `held_version=X.Y.Z`, and the same release verification |

### `lint` (required), standing in for the regular CI
- Workflow YAML parses.
- No trailing whitespace in `src/`.
- **Compatibility:** the pinned version's major must be ≤ `supported_major` in `src/compat.txt`.

### Result
| Who | What happens |
|---|---|
| Team member, regular change | Checks, then 1 approval, then merge |
| Anyone hand-editing the pinned version | `guard` fails, so it can't merge (`--admin` is refused too) |
| Updater app, valid bump | Checks pass, then `bot-merge` merges it with **0 reviews** |
| Updater app, bump that breaks a check | Stays open. Nobody can merge it until the check passes |
| A person requests a rollback (`rollback_to`) | The bot opens a rollback PR. **A person must approve it** (`bot-merge` never merges rollbacks). After merge, bumps pause until the hold is deleted |
| Org owner | Can still change or disable rulesets. That's GitHub's limit, and it shows up in the audit log |

## Why `bot-merge.yml` and not GitHub auto-merge
GitHub's native auto-merge waits until **every** requirement is met. It doesn't apply a ruleset bypass,
so the bot's PR waits forever for an approval. The bypass applies only when the exempt actor merges
explicitly. `bot-merge.yml` does that through `PUT /repos/{repo}/pulls/{n}/merge`, pinned to the verified head
SHA. (`gh pr merge` refuses `BLOCKED` PRs on the client side unless given `--admin`.) See
[lessons.md](lessons.md#1-native-auto-merge-ignores-a-ruleset-bypass).

`bot-merge.yml` uses `workflow_run`, so it runs the copy on `main` with access to secrets. It never checks out PR code,
and it only reads PR metadata through the API.
