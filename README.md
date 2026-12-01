# xrepo-release-consumer (repo B)

Demo consumer repo that works like a busy repo: regular changes go through normal PRs, and one
automation (the updater GitHub App) keeps `upstream/repo-a.version` in sync with repo A's releases.

- `src/`: regular team content. Change it through a PR. It needs `guard` + `lint` and 1 approval.
- `bump-from-a.yml`: woken by repo A (or an hourly cron). It reads A's **latest release itself**, verifies its
  checksum, closes superseded bump PRs, and opens `bump/repo-a-vX.Y.Z` as the updater app.
- `ci.yml`: required checks for every PR:
  - `lint`: regular CI.
  - `guard`: regular PRs pass unless they touch the version file. Bot PRs must be a verified bump and nothing else.
- `bot-merge.yml`: after `ci` passes on a bot PR, it merges it **as the app**. The app is the only actor
  exempt from the approval rule, and the bypass applies only to its explicit merge.

Rulesets: `main-checks` (no bypass), `main-review` (updater app may skip approval, PR-only), and
`bump-branches` (only the app may create or update `bump/**`). `CODEOWNERS` covers `.github/` and the version file.

Needs: repo variables `UPDATER_APP_ID`, `UPDATER_APP_SLUG`, `UPDATER_APP_CLIENT_ID`, and the secret `UPDATER_APP_PRIVATE_KEY`.

Full documentation, including every tested scenario: [docs/](docs/README.md).
