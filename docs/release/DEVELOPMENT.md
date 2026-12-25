# Development setup

Install Node 26.12.1/npm, Git and Xcode Command Line Tools on Apple Silicon. Java/Maven are needed only for Java workflow qualification; prepare the pinned dependencies before offline tests. Do not install or authenticate a provider merely to run unit tests.

```sh
npm ci --ignore-scripts
npm run check
npm run test:extension-host
npm run build:desktop
CODOVYN_HOST_JAVA_VALIDATION=1 npm run test:desktop-host
npm run test:desktop-chat
npm run test:desktop-routing-ui
npm run test:desktop-restoration
npm run package:desktop
```

Run major native suites sequentially. Use isolated profiles/shared storage and recorded process groups. Preserve a failed run's diagnostics; redact secrets before sharing. Never kill by executable name, overwrite an installed app, increase timeouts to hide a failure, or confuse fixtures with real inference.

Metadata-only provider checks: `node scripts/validate-codex-auth.js`, `node scripts/validate-codex-native-worker.js`, and existing OpenCode broker/task initialization harnesses. They do not start sign-in or submit a model prompt. Live tests need a separate approved campaign.

Build artifacts and journals stay out of Git. See [architecture](ARCHITECTURE.md), [distribution](DISTRIBUTION.md), [security](../../SECURITY.md) and the [contributor backlog](CONTRIBUTOR-BACKLOG.md). Maintainers use direct main commits in the current campaign; external contributors should open reviewed PRs once repository access is granted.

## Reporting a native test failure

Keep the original diagnostics local. For a reproducible bug, use the [bug report form](../../.github/ISSUE_TEMPLATE/bug_report.yml) and write a short summary from a disposable profile.

- **Environment** — Give the commit, OS version, architecture, Node version and relevant tool versions.
- **Steps** — Give the suite command, the failing step and a minimal public example. Say whether the run used a fixture, a metadata check or an approved live request.
- **Result** — Compare expected and observed behavior. Include the exit status if known. Replace private paths and identifiers with placeholders.

For example, a fictional fixture report might say “On a fresh profile, `npm run test:desktop-chat` opened the chat panel. I expected the fixture reply to appear, but the panel stayed empty. No live request was made.”

Keep raw logs, screenshots with private content, source from private projects, authentication files, tokens and device codes out of the report. Never attach the task database or its SQLite `-wal` and `-shm` files. If the failure suggests a vulnerability, follow the [security policy](../../SECURITY.md) before posting anything publicly.
