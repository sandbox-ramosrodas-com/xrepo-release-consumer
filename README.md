# xrepo-release-consumer (repo B)

Demo consumer repo. `upstream/repo-a.version` pins the version of repo A in use.

- `bump-from-a.yml`: woken by repo A (or hourly cron). Reads A's **latest release itself**, verifies
  its checksum, and if it is newer opens PR `bump/repo-a-vX.Y.Z` as the **updater app** with
  auto-merge (squash) enabled. Older bump PRs are closed.
- `ci.yml` → required check `validate`: passes only for PRs authored by the updater bot, from a
  `bump/` branch, changing only the version file, to a newer version that matches a verified A release.

`main` is protected by rulesets (no bypass for anyone): PR required, `validate` required (pinned to
GitHub Actions), no force-push/deletion. `bump/**` branches can only be created or updated by the
updater app.

Needs: repo variables `UPDATER_APP_ID`, `UPDATER_APP_SLUG`, secret `UPDATER_APP_PRIVATE_KEY`.
