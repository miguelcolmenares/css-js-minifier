# Agent Instructions — CSS & JS Minifier

This file gives AI coding agents (Copilot, Claude, Cursor, etc.) the load-bearing facts they need to operate safely in this repository. It complements the human-oriented [`CONTRIBUTING.md`](CONTRIBUTING.md) and the runbook in [`.github/instructions/publish-update-extension.instructions.md`](.github/instructions/publish-update-extension.instructions.md).

If any instruction here contradicts something you found in the codebase, the code wins — please report the discrepancy so this file can be updated.

This is the short entry file: what the project is, the commands that run and the hard rules. Everything else is in `.github/agent-docs/`, read on demand. The table below says when.

## Project shape (30-second orientation)

- **What it is:** a VS Code extension that minifies CSS and JavaScript locally (no network).
- **Native modules:** `lightningcss` (CSS) and `oxc-minify` (JS) — both Rust-based, both platform-specific `.node` binaries. Plus `detect-libc` (runtime dependency of `lightningcss` on Linux).
- **Language:** TypeScript, bundled with webpack (`dist/extension.js`).
- **Entry point:** `src/extension.ts` → `src/commands/*` → `src/services/*` → `src/services/strategies/{localCssMinifier,localJsMinifier}.ts`.
- **i18n:** two-layer system (`package.nls.*.json` for static contributions, `l10n/bundle.l10n.*.json` for runtime strings). Seven languages. See [`docs/INTERNATIONALIZATION.md`](docs/INTERNATIONALIZATION.md).
- **Test framework:** VS Code extension test runner (Mocha under the hood). Test suites live under `src/test/`.
- **Package size:** about 6 to 7 MB per `.vsix`, dominated by the native bindings. See `.vscodeignore`.

## Docs to read on demand

Folder: [`.github/agent-docs/`](.github/agent-docs/).

| When you | Read |
| --- | --- |
| Dispatch or change a release, bump a version, touch `release.yml` or `publish-openvsx.yml` | [`release.md`](.github/agent-docs/release.md) |
| Change a workflow, branch protection, Dependabot auto-merge, `engines.vscode` or a native dependency | [`ci-and-automation.md`](.github/agent-docs/ci-and-automation.md) |
| Commit, name a branch, open a PR, change a Husky hook, use `gh` | [`repository-rules.md`](.github/agent-docs/repository-rules.md) |
| Write or run tests, use the VS Code tasks, build and watch | [`testing.md`](.github/agent-docs/testing.md) |
| Change structure, a command, a setting or the validation | [`architecture.md`](.github/agent-docs/architecture.md) |
| Add or change a translation | [`i18n.md`](.github/agent-docs/i18n.md) |
| Write TSDoc | [`tsdoc.md`](.github/agent-docs/tsdoc.md) |
| Add an asset, touch `.vscodeignore`, check the package size | [`package-size.md`](.github/agent-docs/package-size.md) |
| Start a large change | [`README.md`](.github/agent-docs/README.md), the files to read first |

## Hard rules

**Never push a `v*` tag by hand.** The repository's `pre-push` Husky hook will refuse to. Tags come from the release workflow.

`release.yml` and `publish-openvsx.yml` must keep their file names, and `publish-openvsx.yml` must stay a dispatch, never a `uses:` call: the trusted publishers are registered against those names. The pipeline and the reasons are in [`release.md`](.github/agent-docs/release.md).

### Explicit anti-patterns

- ❌ Do **not** run `vsce publish` locally. Marketplace trusted publishing works only from GitHub Actions, and no local route is documented or tested (see "Publish again after a failed publish step" in `publish-update-extension.instructions.md`).
- ❌ Do **not** run `ovsx publish` locally. If `publish-openvsx` fails, fix the cause and dispatch `publish-openvsx.yml` for the same version; it skips targets that are already published. A local publish would also need a token, which is exactly what trusted publishing removed.
- ❌ Do **not** set `OVSX_PAT` anywhere in `publish-openvsx.yml`. `ovsx` reads that variable itself and a token takes precedence over trusted publishing, so one left in the environment silently disables OIDC.
- ❌ If the tag-and-release job succeeds but publish fails, re-running the failed job in the Actions tab is the first recovery step (not tested yet with trusted publishing, see `publish-update-extension.instructions.md`). Do NOT create a new tag for the same version.
- ❌ Do **not** push tags manually. `pre-push` will block you.
- ❌ Do **not** try to delete or re-tag a `v*` — the ruleset blocks it and the fix is always "bump to the next version".
- ❌ Do **not** add a `push: tags: v*` trigger back to `release.yml`. It defeats the purpose of preflight-gated tag creation.
- ❌ Do **not** use `git commit --amend --no-edit` on a tagged commit — the tag now points to an old sha.
- ❌ Do **not** attempt to push directly to `master`. A repository ruleset (`Protect master`, id `19564892`) blocks it — every change must arrive via pull request, even for the owner. See [Branch protection](.github/agent-docs/ci-and-automation.md#branch-protection-master).

### Pre-Commit Testing

- **CRITICAL**: Always run "Test: Run All Tests" before committing/pushing changes
- **Validates**: TypeScript compilation, webpack build, ESLint rules, and all extension functionality
- **Test Suite**: 52 comprehensive tests covering all minification scenarios and edge cases
- **Never commit**: Code that fails tests, has compilation errors, or doesn't pass linting

## GitHub CLI Commands

- **CRITICAL**: Always use `PAGER=cat` or pipe to `| cat` with GitHub CLI commands

## Repository conventions

- All technical content is in English. Commit messages follow Conventional Commits, enforced by the `commit-msg` hook. Every change reaches `master` by pull request. Details: [`repository-rules.md`](.github/agent-docs/repository-rules.md).

## Commands that run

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

## When in doubt

- **Never guess at a version number.** Read `package.json`.
- **Never guess at a translation key.** Read the corresponding `.json` bundle.
- **Never introduce a shortcut that bypasses the release preflight.** The preflight exists because tag immutability + a changed or deleted Marketplace policy are a real footgun combination.
- **Never commit / push secrets.** There is no publishing token to protect: Marketplace and Open VSX both use trusted publishing (OIDC).

**Last updated:** 2026-11-05 (Open VSX namespace verified; publishing there moved to trusted publishing, so `release.yml` dispatches `publish-openvsx.yml` instead of calling it).
