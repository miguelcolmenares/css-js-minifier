# CI, branch protection and automation

Read this when you change a workflow, the CI matrix, branch protection, Dependabot auto-merge, `engines.vscode` or a native dependency. The hard rules are in [`AGENTS.md`](../../AGENTS.md).

## Branch protection (`master`)

Enforced by repository ruleset **`Protect master`** (id `19564892`, target = default branch, `bypass_actors = []` → no one bypasses, not even the owner):

| Rule | Effect |
| --- | --- |
| `deletion` | `master` cannot be deleted. |
| `non_fast_forward` | Force-pushes to `master` are rejected. |
| `pull_request` (approvals = 0) | Every change must arrive via PR. Direct `git push origin master` is refused. Zero approvals required — the maintainer can self-merge — but the PR object must exist so checks can run and the history is auditable. |
| `required_status_checks` | The PR cannot be merged until all four of these checks pass: `Test on ubuntu-latest`, `Test on macos-latest`, `Test on windows-latest` (from `Build - Master`), and `Analyze (javascript-typescript)` (from CodeQL). These four run on **every** PR to `master` regardless of what files it touches, so they never cause "waiting for a check that never runs" deadlocks. The Ubuntu job runs on the pinned `ubuntu-26.04` runner but is deliberately still *named* `Test on ubuntu-latest` (see `master.yml`), so renaming it would deadlock every PR. |

**Not required (deliberate):** the eight `Build & Release` matrix jobs are gated by a path filter (only run when `src/**`, `package.json`, `package-lock.json`, `.vscodeignore`, `webpack.config.cjs`, `scripts/verify-vsix-activation.mjs`, or `.github/workflows/release.yml` change), so requiring them would block docs-only PRs that never trigger them. They still run — and their failure is still visible — on every relevant PR. The three VS Code version workflows are not required either, and they are path-filtered (see [Cross-platform CI matrix](#cross-platform-ci-matrix)).

**Rules companion:** the tag ruleset **`Immutable release tags (v*)`** (id `19533762`) blocks `deletion` and `non_fast_forward` on `refs/tags/v*`, making every published version permanent.

## Cross-platform CI matrix

The `Build & Release` workflow runs an 8-target matrix (six platforms plus two Alpine/musl targets) on every relevant PR and every release dispatch:

| Runner | Target | Binary validated |
| --- | --- | --- |
| `macos-15-intel` | `darwin-x64` | Intel Mac |
| `macos-latest` | `darwin-arm64` | Apple Silicon |
| `ubuntu-26.04` | `linux-x64` | 64-bit Linux (glibc) |
| `ubuntu-24.04-arm` | `linux-arm64` | ARM Linux (glibc) |
| `windows-latest` | `win32-x64` | 64-bit Windows |
| `windows-11-arm` | `win32-arm64` | ARM Windows |
| `ubuntu-26.04` | `alpine-x64` | 64-bit Alpine Linux (musl) |
| `ubuntu-24.04-arm` | `alpine-arm64` | ARM Alpine Linux (musl) |

Each runner:

1. `npm ci` — installs the native optional dependencies for its platform. The `alpine-*` targets are built on the glibc Linux runners with `npm ci --libc=musl` (so `oxc-minify` installs its musl binding) and the glibc-only `lightningcss-linux-*-gnu` binding is deleted before packaging.
2. `npm run package` — webpack production bundle.
3. `npx vsce package --target <t>` — produces a platform-tagged `.vsix`.
4. `node scripts/verify-vsix-activation.mjs <vsix>` — extracts the archive, `require()`s `lightningcss` and `oxc-minify`, and calls each once to make sure the binary loads on that platform. The `alpine-*` targets run this inside a `node:24-alpine` container with `--expect-libc musl`, because musl bindings only load on a musl host.

`verify-vsix-activation.mjs` exit codes:

- `0` — binaries load and execute.
- `1` — binding regression (missing / wrong architecture / undefined export).
- `2` — infrastructure failure (extraction failed, missing files, unexpected `.vsix` layout).

If you add a new native dependency, update both `.vscodeignore` (to whitelist the extra `.node` files) and the smoke script so it exercises the new module.

**VS Code version workflows.** `test-vscode-minimum.yml`, `test-vscode-stable.yml` and `test-vscode-insiders.yml` run their test matrix on a pull request only when a change can affect the test results: `src/**`, `package.json`, `package-lock.json`, `webpack.config.cjs`, `tsconfig.json`, `tsdoc.json`, `eslint.config.mjs`, `.vscode-test.mjs`, `l10n/**`, `package.nls*.json`, `scripts/**`, or the workflow file itself. A Markdown-only PR starts none of them. `test-vscode-minimum.yml` runs Ubuntu and Windows only: macOS at the same VS Code version is already run by `Test on macos-latest` in `master.yml`, a required check, so the minimum workflow does not repeat it. Their `push` trigger to `master` is not filtered, so `master` is always tested. `test-vscode-insiders.yml` also runs daily on a schedule and on `workflow_dispatch`, because Insiders changes upstream rather than with a PR. `test-vscode-minimum.yml` and `test-vscode-stable.yml` (and `master.yml`) have a `workflow_dispatch` trigger too, for the Dependabot auto-merge to use (see [Dependabot auto-merge](#dependabot-auto-merge)); a run started that way shows `github-actions[bot]` as the actor and is expected. A new push to a PR cancels the superseded run of the same workflow, including `master.yml`; runs on `master` are never cancelled.

### Add a new native dependency

1. `npm install <package>` — will add to `dependencies` or `optionalDependencies`.
2. Whitelist the `.node` binaries in `.vscodeignore`.
3. Extend `scripts/verify-vsix-activation.mjs` to `require()` the new module and call a small function.
4. Open PR; the 8-target matrix will validate on every runner.

## Dependabot auto-merge

`.github/workflows/auto-merge-dependabot.yml` squash-merges a Dependabot PR when `mergeable_state` is `clean` (every check, required or not, has passed), the author is `dependabot[bot]` and the update is **minor or patch**. A **major** update, or a group that contains one, is never merged by the workflow: it stays open for a human, and so does a PR whose update type cannot be read. Majors are left for review on purpose; do not "fix" that.

- It listens to every workflow that runs on a pull request (`Build - Master`, `Build & Release`, `CodeQL`, `Docs` and the three `Test VS Code ...`), so the one that finishes last triggers it. **When a workflow that runs on `pull_request` is added, renamed or removed, update the `workflow_run.workflows` list.** A name that no longer matches fails silently.
- It never checks out PR code and passes nothing PR-controlled into a shell. Keep it that way: it runs from `master` with a write token.
- A merge made with `GITHUB_TOKEN` does not start the workflows that have a `push` to `master` trigger (GitHub starts no workflow from that token's events, except `workflow_dispatch`). So after every real merge the job dispatches `master.yml`, `test-vscode-minimum.yml` and `test-vscode-stable.yml` on `master`, plus `docs.yml` when the merged PR changed `site/**`, `docs/**`, `examples/**`, `README.md`, `CHANGELOG.md` or `docs.yml`. Insiders is left to its daily run. The dispatch is skipped when `master` already moved past the merge commit, and a failed dispatch is only a warning. This is why the job has `actions: write` (job level only, never workflow level). **Do not rename the jobs of those workflows** (`Test on ubuntu-latest` is a required check), and keep `workflow_dispatch` in their `on:` block, or the dispatch fails with a warning and `master` goes untested after an auto-merge.
- `gh workflow run auto-merge-dependabot.yml -f pr_number=N` is a dry run (it only reports). Add `-f dry_run=false` to really merge.

## Minimum VS Code version policy

**`engines.vscode` tracks the latest stable VS Code that `@types/vscode` supports.** The project deliberately keeps the floor current rather than supporting old editors, and lets Dependabot's `@types/vscode` bump drive it.

`vsce package` aborts when `@types/vscode` is newer than `engines.vscode` (`@types/vscode ^X greater than engines.vscode ^Y`), which fails all eight `Build <target>` jobs in `release.yml`. The `Test on <os>` and CodeQL checks still pass, so the PR looks mergeable even though the release matrix is red. Do not "fix" that failure by pinning or ignoring `@types/vscode` (an `ignore` entry in `dependabot.yml` was tried and rejected); raise the floor instead.

When a Dependabot PR bumps `@types/vscode`, push these changes onto the same PR, all to the same version:

- `package.json` and `package-lock.json`: `engines.vscode`.
- `.github/workflows/master.yml` and `.github/workflows/test-vscode-minimum.yml`: `VSCODE_VERSION` and the job names. The workflow name in `test-vscode-minimum.yml` (`Test VS Code Minimum`) carries no version on purpose and must not change: `.github/workflows/auto-merge-dependabot.yml` waits for it by that exact name in its `workflow_run` list.
- `.vscode-test.mjs`: the `VSCODE_VERSION` fallback.
- `README.md` (badge and version list), `CONTRIBUTING.md` (requirement line), `docs/FAQ.md` and `docs/INSTALL.md` (the minimum version in the text).
- `CHANGELOG.md`: update the existing Unreleased entry on the minimum version rather than adding a new one, since nothing shipped in between.

The floor is a minimum, not a maximum: newer VS Code versions keep working, and only users who have not updated stop receiving new releases. A newer stable VS Code than `@types/vscode` supports cannot be declared yet; wait for the `@types/vscode` release.

## Security & Code Quality

- **CodeQL**: Automated security scanning runs on push, PRs, and weekly schedule
- **Dependabot**: Monitors for security vulnerabilities in dependencies

- **Critical**: Monitor auto-merged PRs and manual intervention available if needed
