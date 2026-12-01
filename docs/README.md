# Docs: cross-repo release → bot-only bump PR

This repo (`xrepo-release-consumer`, **repo B**) pins the version of
[`xrepo-release-source`](https://github.com/sandbox-ramosrodas-com/xrepo-release-source) (**repo A**) in
`upstream/repo-a.version`. Every release of A produces a PR here, opened by a GitHub App, which merges
itself once the checks pass. People keep making regular changes through normal reviewed PRs.

| Doc | What's in it |
|---|---|
| [architecture.md](architecture.md) | The flow, the two apps, the token exchange, and how the rules are enforced |
| [scenarios.md](scenarios.md) | Every scenario tested: how to run it, what to expect, and what happened (with PR and run numbers) |
| [operations.md](operations.md) | Day-to-day runbook: setup, merging your own PR in a solo sandbox, break-glass, recovering a stuck bump PR, cleanup |
| [lessons.md](lessons.md) | Findings that weren't obvious up front (auto-merge vs bypass, stale merge refs, races…) |

## At a glance
```
repo A  VERSION changes on main
  └─ release.yml: validate X.Y.Z → tar.gz + sha256 → GitHub release vX.Y.Z
       └─ sender app token (actions:write on B only) → workflow_dispatch bump-from-a.yml in B

repo B  bump-from-a.yml (also hourly :17)
  └─ updater app token (contents + pull_requests on B only)
       read A's latest release itself → verify sha256 → newer than pin?
       close superseded bump PRs → (re)build bump/repo-a-vX.Y.Z from current main → open PR
     ci.yml on the PR: guard + lint (required, no bypass for anyone)
     bot-merge.yml on ci success: the updater app merges explicitly (it is the only actor exempt from the approval rule)
```

Environment: org `sandbox-ramosrodas-com` (GitHub Free, so both repos are **public** to get rulesets and
required checks). Everything here also works on **GitHub Enterprise** with private repos.
