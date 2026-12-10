# Agent Instructions — CSS & JS Minifier

This file gives AI coding agents (Copilot, Claude, Cursor, etc.) the load-bearing facts they need to operate safely in this repository. It complements the human-oriented [`CONTRIBUTING.md`](CONTRIBUTING.md) and the runbook in [`.github/instructions/publish-update-extension.instructions.md`](.github/instructions/publish-update-extension.instructions.md).

If any instruction here contradicts something you found in the codebase, the code wins — please report the discrepancy so this file can be updated.

---

## Project shape (30-second orientation)

- **What it is:** a VS Code extension that minifies CSS and JavaScript locally (no network).
- **Native modules:** `lightningcss` (CSS) and `oxc-minify` (JS) — both Rust-based, both platform-specific `.node` binaries. Plus `detect-libc` (runtime dependency of `lightningcss` on Linux).
- **Language:** TypeScript, bundled with webpack (`dist/extension.js`).
- **Entry point:** `src/extension.ts` → `src/commands/*` → `src/services/*` → `src/services/strategies/{localCssMinifier,localJsMinifier}.ts`.
- **i18n:** two-layer system (`package.nls.*.json` for static contributions, `l10n/bundle.l10n.*.json` for runtime strings). Seven languages. See [`docs/INTERNATIONALIZATION.md`](docs/INTERNATIONALIZATION.md).
- **Test framework:** VS Code extension test runner (Mocha under the hood). Test suites live under `src/test/`.
- **Package size:** about 6 to 7 MB per `.vsix`, dominated by the native bindings. See `.vscodeignore`.

---

## Release flow (the important one)

**Never push a `v*` tag by hand.** The repository's `pre-push` Husky hook will refuse to. Tags come from the release workflow.

### End-to-end pipeline

```text
1. PR bumps package.json + CHANGELOG.md            (contributor / maintainer)
2. PR is squash-merged to master                   (maintainer)
3. gh workflow run release.yml -f version=X.Y.Z    (maintainer)
   ├─ preflight       — version match, changelog present, tag unused, Marketplace accepts this workflow (OIDC)
   ├─ build matrix    — 8 targets, .vsix per target, activation smoke test
   ├─ tag-and-release — annotated tag pushed, GitHub Release with .vsix assets
   ├─ publish         — vsce publish --oidc --packagePath dist/*.vsix     (VS Code Marketplace)
   └─ publish-openvsx — dispatches publish-openvsx.yml, which runs ovsx publish (Open VSX, OIDC)
```

`publish` and `publish-openvsx` both start after `tag-and-release` and are independent: a failure on one registry never blocks the other.

`publish-openvsx` is only a dispatcher. It runs `gh workflow run publish-openvsx.yml`, so the Open VSX publish happens in its own workflow run and cannot fail the release; the release job's summary links to it. The same command backfills or retries a version that already has a GitHub Release (`gh workflow run publish-openvsx.yml -f version=X.Y.Z`): it downloads the `.vsix` files from that release, and `--skip-duplicate` makes a target that is already on Open VSX a no-op.

**`publish-openvsx.yml` must stay a dispatch, not a `uses:` call.** It authenticates with Open VSX trusted publishing (OIDC) and no stored token. The trusted publisher registered at open-vsx.org names the file `publish-openvsx.yml`, and Open VSX matches the OIDC `workflow_ref` claim (it records `job_workflow_ref` without matching it). With `workflow_call` that claim names the *calling* workflow, so a reusable call would present `release.yml` and the token exchange would be refused. Renaming the file, or turning the dispatch back into `uses:`, breaks publishing until the registration is deleted and recreated.

### Why this design

Two invariants are enforced by external systems and drive every decision:

1. **Tag immutability.** The repository ruleset on `refs/tags/v*` blocks `deletion` and `non_fast_forward`. A pushed `v1.x.y` cannot be moved, deleted, or overwritten — ever.
2. **The Marketplace trusted publishing policy can change without a commit to blame.** If it is deleted, or stops naming this repository and `release.yml`, we must catch it **before** creating a tag on GitHub, otherwise the tag becomes an orphan (exists on GitHub, missing on Marketplace, and unfixable because of #1).

The preflight-first release workflow gives us: if the policy is broken, nothing gets created anywhere; if it is fine, the tag is created and immediately published, in one atomic-ish sequence.

**The Marketplace publish uses trusted publishing, with no stored token.** `vsce publish --oidc` gets a GitHub OIDC token for the audience `marketplace.visualstudio.com` and exchanges it for a credential that lives up to 15 minutes. It replaced the `VSCE_PAT` secret, because Microsoft retired global Azure DevOps PATs on 2026-12-01 (issue [#180](https://github.com/miguelcolmenares/css-js-minifier/issues/180)). `vsce verify-pat` has no OIDC mode, so the preflight does the token exchange itself and stops before any upload.

**`release.yml` must keep its file name.** The policy registered on the `miguel-colmenares` publisher (Trusted Publishing tab) names the repository `miguelcolmenares/css-js-minifier` and the workflow `release.yml`. Renaming the file, or moving the `publish` job into another workflow, breaks publishing until a new policy is created. Both `preflight` and `publish` need `id-token: write`.

### What to check before dispatching a release

- `package.json` on `master` has the intended version.
- `CHANGELOG.md` has a heading matching `^## \[X.Y.Z\]`.
- The tag `vX.Y.Z` does not already exist on `origin` (workflow will refuse otherwise).
- The Trusted Publishing tab of the `miguel-colmenares` publisher has a policy for `miguelcolmenares/css-js-minifier` and `release.yml`. No repository secret is needed.
- Open VSX needs **no secret**: the `miguel-colmenares` namespace is verified, the Eclipse Publisher Agreement is signed, and a trusted publisher for `publish-openvsx.yml` is registered, so the publish authenticates with OIDC. Nothing about it is checked in `preflight` because there is no credential to check; a failure there happens after the tag exists and is retried by dispatching `publish-openvsx.yml` again. To confirm the registry side at any time: `curl -s https://open-vsx.org/api/miguel-colmenares | jq '.verified'` returns `true`.

The workflow re-checks the first four in its `preflight` job (the policy through the OIDC token exchange), so you can't accidentally skip them.

### Explicit anti-patterns

- ❌ Do **not** run `vsce publish` locally. Marketplace trusted publishing works only from GitHub Actions, and no local route is documented or tested (see "Publish again after a failed publish step" in `publish-update-extension.instructions.md`).
- ❌ Do **not** run `ovsx publish` locally. If `publish-openvsx` fails, fix the cause and dispatch `publish-openvsx.yml` for the same version; it skips targets that are already published. A local publish would also need a token, which is exactly what trusted publishing removed.
- ❌ Do **not** set `OVSX_PAT` anywhere in `publish-openvsx.yml`. `ovsx` reads that variable itself and a token takes precedence over trusted publishing, so one left in the environment silently disables OIDC.
- ❌ If the tag-and-release job succeeds but publish fails, re-running the failed job in the Actions tab is the first recovery step (not tested yet with trusted publishing, see `publish-update-extension.instructions.md`). Do NOT create a new tag for the same version.
- ❌ Do **not** push tags manually. `pre-push` will block you.
- ❌ Do **not** try to delete or re-tag a `v*` — the ruleset blocks it and the fix is always "bump to the next version".
- ❌ Do **not** add a `push: tags: v*` trigger back to `release.yml`. It defeats the purpose of preflight-gated tag creation.
- ❌ Do **not** use `git commit --amend --no-edit` on a tagged commit — the tag now points to an old sha.
- ❌ Do **not** attempt to push directly to `master`. A repository ruleset (`Protect master`, id `19564892`) blocks it — every change must arrive via pull request, even for the owner. See [Branch protection](#branch-protection-master).

---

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

---

## Repository conventions

### Language

All technical content (code, comments, commits, PR titles, PR descriptions, issues, workflows, scripts, docs) is in **English**. User-facing UI strings live in the `l10n/` and `package.nls.*` bundles.

### Commit messages (Conventional Commits)

Enforced by Husky (`commit-msg` hook). Format:

```text
<type>[optional scope][optional !]: <description>
```

Allowed types: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `revert`.

Examples:

- `feat: Add support for Turkish translation`
- `fix(activation): Handle missing detect-libc on Linux`
- `chore!: Drop Node 18 support`

Merge commits (`Merge …`), reverts (`Revert …`), and fixup/squash commits (`fixup! …`, `squash! …`) bypass the check automatically.

### Branch naming

- `feature/<description>` for new features
- `fix/<description>` for bug fixes
- `chore/<description>` for maintenance
- `docs/<description>` for documentation-only changes
- `refactor/<description>` for internal refactors

### Documentation (TSDoc)

All TypeScript doc comments follow the [TSDoc](https://tsdoc.org/) specification, enforced at lint time by `eslint-plugin-tsdoc` (`tsdoc/syntax: "error"`).

CI also runs the `TSDoc` job of [`master.yml`](.github/workflows/master.yml), the `miguelcolmenares/jsdoc-to-tsdoc` Action pinned by commit SHA. It fails when an export has no TSDoc comment, when a comment has a syntax error, or when a legacy JSDoc tag is left. It excludes `site/src/presentation/components/ui/**`, the generated shadcn components. Test files are not checked, because the Action skips them by default. To run it locally on Node 24: `npx --yes jsdoc-to-tsdoc@1.0.0 check --exclude "**/components/ui/**"`.

**Key rules:**

- No `{type}` annotations in `@param` or `@returns` — TypeScript provides the types.
- No redundant tags: `@function`, `@async`, `@interface`, `@enum`, `@module` are not used.
- File-level docs use `@packageDocumentation` (not `@fileoverview`).
- Extended descriptions go in `@remarks` blocks (separate from the summary).
- Side effects are documented under `@remarks`, not a custom `@sideEffects` tag.
- Custom block tags `@since`, `@version`, `@author` are defined in `tsdoc.json`.

**Canonical function comment:**

````typescript
/**
 * Brief summary (one sentence, no tag).
 *
 * @remarks
 * Extended description, implementation details, side effects.
 *
 * @param name - Description without type braces
 * @returns Description without type braces
 *
 * @throws When something goes wrong
 *
 * @example
 * ```typescript
 * const result = doSomething('input');
 * ```
 */
````

**File header (entry points only):**

```typescript
/**
 * @packageDocumentation
 * One-line module summary.
 *
 * Extended description of what this module provides.
 *
 * @author Miguel Colmenares
 * @version X.Y.Z
 * @since X.Y.Z
 */
```

See [`.github/instructions/tsdoc-standards.instructions.md`](.github/instructions/tsdoc-standards.instructions.md) for the full reference.

### PR conventions

- Title uses the same format as commit messages (`type: description`).
- Description includes what changed, why, and how to test.
- PRs that touch `src/**`, `package.json`, `package-lock.json`, `.vscodeignore`, `scripts/verify-vsix-activation.mjs`, `webpack.config.cjs`, or `.github/workflows/release.yml` automatically trigger the 8-target build matrix.
- Reviewer waits for all 8 matrix jobs to be green before merging. For PRs that do not touch the path-filtered files, the 8-target matrix will not run; proceed with merging once the four required status checks pass.

---

## Git hooks (Husky)

Installed via `npm ci` (the `prepare` script runs `husky`). Located in `.husky/`.

| Hook | Purpose | Bypass |
| --- | --- | --- |
| `pre-commit` | Runs `npm run lint` on the whole `src/` tree (~2–5 s), and — when `package.json` version is bumped in the staged diff — requires `CHANGELOG.md` to be staged in the same commit with a matching `## [X.Y.Z]` heading (same regex the release workflow uses) | `git commit --no-verify` |
| `commit-msg` | Enforces Conventional Commit format on the subject line | `git commit --no-verify` |
| `pre-push` | Refuses to push any `refs/tags/v*` (release tags must come from the workflow) | `git push --no-verify` — use only when explicitly recovering from an outage |

If you need to disable Husky entirely for a single command (e.g. inside a container that doesn't have Node), prepend `HUSKY=0`:

```bash
HUSKY=0 git commit -m "chore: emergency commit"
```

### Why there is no `pre-tag` or `pre-release` hook

Git does not expose any hook that fires on `git tag`, and Husky can only wrap hooks that Git actually dispatches. The closest equivalents we use instead:

- **`pre-push` intercepts tag push.** A tag that only exists locally has no impact on the release pipeline, so blocking its creation is unnecessary; blocking the push is what matters. Our `pre-push` rejects any ref update whose remote name starts with `refs/tags/v`.
- **`pre-commit` intercepts the bump commit.** The moment before a release is committed (version bump + changelog) is our practical "pre-release" moment. Failing there keeps a mismatched bump/changelog from ever landing on master, which in turn keeps the release workflow's preflight from ever needing to reject it.

There is a Git hook called `reference-transaction` (introduced in Git 2.28) that can intercept local tag creation. We deliberately do not use it: it would also block `git tag` for local experimentation, and it adds no protection over `pre-push` because an un-pushed tag cannot burn a version.

---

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

---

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

---

## Dependabot auto-merge

`.github/workflows/auto-merge-dependabot.yml` squash-merges a Dependabot PR when `mergeable_state` is `clean` (every check, required or not, has passed), the author is `dependabot[bot]` and the update is **minor or patch**. A **major** update, or a group that contains one, is never merged by the workflow: it stays open for a human, and so does a PR whose update type cannot be read. Majors are left for review on purpose; do not "fix" that.

- It listens to every workflow that runs on a pull request (`Build - Master`, `Build & Release`, `CodeQL`, `Docs` and the three `Test VS Code ...`), so the one that finishes last triggers it. **When a workflow that runs on `pull_request` is added, renamed or removed, update the `workflow_run.workflows` list.** A name that no longer matches fails silently.
- It never checks out PR code and passes nothing PR-controlled into a shell. Keep it that way: it runs from `master` with a write token.
- A merge made with `GITHUB_TOKEN` does not start the workflows that have a `push` to `master` trigger (GitHub starts no workflow from that token's events, except `workflow_dispatch`). So after every real merge the job dispatches `master.yml`, `test-vscode-minimum.yml` and `test-vscode-stable.yml` on `master`, plus `docs.yml` when the merged PR changed `site/**`, `docs/**`, `examples/**`, `README.md`, `CHANGELOG.md` or `docs.yml`. Insiders is left to its daily run. The dispatch is skipped when `master` already moved past the merge commit, and a failed dispatch is only a warning. This is why the job has `actions: write` (job level only, never workflow level). **Do not rename the jobs of those workflows** (`Test on ubuntu-latest` is a required check), and keep `workflow_dispatch` in their `on:` block, or the dispatch fails with a warning and `master` goes untested after an auto-merge.
- `gh workflow run auto-merge-dependabot.yml -f pr_number=N` is a dry run (it only reports). Add `-f dry_run=false` to really merge.

---

## Testing

**Local — VS Code tasks** (`Cmd/Ctrl + Shift + P` → **Tasks: Run Task**):

- `Test: Run All Tests` — full suite (~2 min).
- `Test: Configuration Suite Only` — 12 tests (~20 s).
- `Test: Main Functionality Suite Only` — 25 tests (~1.5 min).
- `Test: Internationalization (i18n) Suite Only` — translation consistency.

**Local — CLI:**

```bash
npm test            # full suite
npm run pretest     # compile + lint + copy fixtures (no test run)
npm run test:coverage # coverage summary for src/** + coverage/lcov.info (see docs/TESTING-GUIDE.md)
npm run lint         # just ESLint
npm run lint:md      # markdownlint over the tracked Markdown (report only)
npm run format       # write prettier formatting (TypeScript, JSON, cjs/mjs)
npm run format:check # check without writing
```

Prettier does not touch Markdown — `*.md` is in `.prettierignore` and
`markdownlint-cli2` owns it instead, configured in `.markdownlint-cli2.jsonc`.
Never run `markdownlint-cli2 --fix` blind: the rules whose fixes rewrite code
spans or renumber lists are disabled precisely because those rewrites change
meaning silently, and the config says so rule by rule.

`format:check` and `lint:md` both run in CI, in the `Format & Markdown` job of
[`master.yml`](.github/workflows/master.yml).

**Important:** `run_task` in VS Code returns "success" when the task **starts**, not when it finishes. Long-running tasks (like `Test: Run All Tests`) need to be awaited via `get_task_output` or `terminal_last_command`. Do not assume success from the launch response alone.

---

## Common operations cheat sheet

### Add a new translation language

1. Create `package.nls.<locale>.json` (15 keys — copy from `package.nls.json`, translate values). These stay as dotted symbolic keys because VS Code's `%placeholder%` mechanism for `package.json` contributions has no English-as-key equivalent.
2. Create `l10n/bundle.l10n.<locale>.json` (14 keys — the keys are the English source strings themselves, per the v1.3.3 `vscode.l10n` migration; copy from `l10n/bundle.l10n.json` and translate the values).
3. Add the locale to the arrays in `src/test/i18n.test.ts`.
4. Run `Test: Internationalization (i18n) Suite Only` to verify key parity.
5. See [`docs/INTERNATIONALIZATION.md`](docs/INTERNATIONALIZATION.md) for details.

### Add a new native dependency

1. `npm install <package>` — will add to `dependencies` or `optionalDependencies`.
2. Whitelist the `.node` binaries in `.vscodeignore`.
3. Extend `scripts/verify-vsix-activation.mjs` to `require()` the new module and call a small function.
4. Open PR; the 8-target matrix will validate on every runner.

### Add / modify a Husky hook

1. Create or edit the script in `.husky/<hook-name>`.
2. `chmod +x .husky/<hook-name>`.
3. Test locally with a fake commit / push scenario before pushing.
4. Update the "Git hooks" table in this file.

### Cut a new release

Follow the release runbook in `publish-update-extension.instructions.md` (linked in the intro) — it is authoritative.

Short version:

```bash
# 1. Bump + changelog PR, get merged.
# 2. Dispatch release. The preflight checks the Marketplace policy.
gh workflow run release.yml -f version=X.Y.Z
```

---

## Files an agent should read before large changes

- [`README.md`](README.md) — user-facing overview.
- [`CONTRIBUTING.md`](CONTRIBUTING.md) — contributor workflow.
- [`.github/copilot-instructions.md`](.github/copilot-instructions.md) — extended developer notes (architecture, testing, i18n details, package size optimization).
- `.github/instructions/publish-update-extension.instructions.md` — release runbook (already imported via the intro reference).
- [`.github/instructions/github-cli-usage.instructions.md`](.github/instructions/github-cli-usage.instructions.md) — how to use `gh` in this repo (always pipe to `cat` / set `GH_PAGER=cat`).
- [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) — module boundaries.
- [`docs/INTERNATIONALIZATION.md`](docs/INTERNATIONALIZATION.md) — i18n architecture.

---

## When in doubt

- **Never guess at a version number.** Read `package.json`.
- **Never guess at a translation key.** Read the corresponding `.json` bundle.
- **Never introduce a shortcut that bypasses the release preflight.** The preflight exists because tag immutability + a changed or deleted Marketplace policy are a real footgun combination.
- **Never commit / push secrets.** There is no publishing token to protect: Marketplace and Open VSX both use trusted publishing (OIDC).

---

**Last updated:** 2026-11-05 (Open VSX namespace verified; publishing there moved to trusted publishing, so `release.yml` dispatches `publish-openvsx.yml` instead of calling it).
