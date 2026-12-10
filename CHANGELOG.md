# Change Log

All notable changes to the "css-js-minifier" extension will be documented in this file.

Check [Keep a Changelog](http://keepachangelog.com/) for recommendations on how to structure this file.

## [Unreleased]

### Changed

- **The Marketplace publish uses trusted publishing instead of `VSCE_PAT`** ([#180](https://github.com/miguelcolmenares/css-js-minifier/issues/180)). Microsoft retired global Azure DevOps Personal Access Tokens on 2026-12-01, and ours was a global one. `release.yml` now publishes with `vsce publish --oidc`, which exchanges a GitHub OIDC token for a short-lived credential, so there is no secret to store or rotate. The `preflight` job gets `id-token: write` and does the same token exchange before any tag is created, because `vsce verify-pat` has no OIDC mode. The policy registered on the `miguel-colmenares` publisher names `release.yml`, so the file must keep its name. The `verify-marketplace-auth.yml` workflow is removed: it could not authenticate under a policy tied to `release.yml`. `AGENTS.md`, `CONTRIBUTING.md`, the Copilot instructions, the `pre-push` hook text and the publishing runbook follow. Delete the `VSCE_PAT` repository secret after the first release that publishes this way.
- **CI checks that every export has a TSDoc comment.** A new `TSDoc` job in [`master.yml`](.github/workflows/master.yml) runs the [`jsdoc-to-tsdoc`](https://github.com/miguelcolmenares/jsdoc-to-tsdoc) Action. ESLint checked only the syntax of the comments that exist, so an export without a comment passed. The generated shadcn components under `site/src/presentation/components/ui/` are excluded. `AGENTS.md` and `CONTRIBUTING.md` describe the check.
- **CI runs on Node 24**, the standard for all repositories, instead of Node 20 (Node 22 in the Open VSX publish). That covers every workflow in `.github/workflows`, and the Alpine activation check now runs in a `node:24-alpine` container. `CONTRIBUTING.md` and the docs follow.
- **`@vscode/vsce` is a development dependency**, so `npx vsce` runs the copy installed by `npm ci`. Before, `npx vsce` had no local binary, downloaded the deprecated `vsce@2.15.0` on every build job, and the Windows runner sometimes failed cleaning the `npx` cache (`EPERM`), which failed `Build win32-x64`. The packaged `.vsix` has the same files, except that `README.md` and `CHANGELOG.md` are stored in lower case. Dependabot now keeps it up to date.
- **Minimum VS Code version raised to `1.145.0`** to match the `@types/vscode` bump to `^1.145.0`. `vsce` refuses to package when `@types/vscode` is newer than `engines.vscode`: it exits 1 with `@types/vscode ^1.145.0 greater than engines.vscode ^1.144.0`, which failed all eight `Build <target>` jobs. The `test-vscode-minimum` workflow, the `VSCODE_VERSION` pin in [`.github/workflows/master.yml`](.github/workflows/master.yml), the `VSCODE_VERSION` fallback in [`.vscode-test.mjs`](.vscode-test.mjs), the README badge, `CONTRIBUTING.md`, `docs/FAQ.md` and `docs/INSTALL.md` now all reference `1.145.0`. Users still on 1.144 stop receiving updates until they upgrade.
- **Minimum VS Code version raised to `1.146.0`** to match the `@types/vscode` bump to `^1.146.0`, for the same reason as the 1.145.0 raise above: `vsce` exits 1 with `@types/vscode ^1.146.0 greater than engines.vscode ^1.145.0` and all eight `Build <target>` jobs fail. `engines.vscode`, the `test-vscode-minimum` workflow, the `VSCODE_VERSION` pin in [`.github/workflows/master.yml`](.github/workflows/master.yml), the `VSCODE_VERSION` fallback in [`.vscode-test.mjs`](.vscode-test.mjs), the README badge, `CONTRIBUTING.md`, `docs/FAQ.md` and `docs/INSTALL.md` now reference `1.146.0`. Users still on 1.145 stop receiving updates until they upgrade.

## [1.3.5] - 2026-11-07

### Added

- **Publishing to [Open VSX](https://open-vsx.org)**, the registry used by VSCodium, Eclipse Theia, Gitpod and other VS Code forks, with **no stored token**. A new [`publish-openvsx.yml`](.github/workflows/publish-openvsx.yml) workflow downloads the platform `.vsix` files from the GitHub Release and publishes them with `ovsx publish --trusted-publishing`, which exchanges the run's OIDC ID token for a publishing token that lives a few minutes and is scoped to this one extension, so both registries serve identical artifacts and there is no `OVSX_PAT` to rotate or leak. One `ovsx` call handles every target, so the token exchange and the registry lookups happen once per release instead of once per package, and `--skip-duplicate` replaces a public-API check that could not see an inactive version. `release.yml` starts it as a `publish-openvsx` job in parallel with the Marketplace `publish` job, and the two do not block each other. It can also be dispatched alone for a version that already has a release, to backfill or retry; targets already on Open VSX are skipped. The `miguel-colmenares` namespace is verified on open-vsx.org and `miguel-colmenares.css-js-minifier` is active there, so [`docs/INSTALL.md`](docs/INSTALL.md), the README and the FAQ now document Open VSX as a real install route instead of one that is coming ([#240](https://github.com/miguelcolmenares/css-js-minifier/issues/240)).
- **`release.yml` starts the Open VSX publish with `gh workflow run` instead of calling it as a reusable workflow**, which trusted publishing requires. Open VSX matches the OIDC `workflow_ref` claim against the registered workflow filename, and under `workflow_call` that claim names the *calling* workflow, so a called `publish-openvsx.yml` would present `release.yml` and be refused. The publish now runs as its own workflow run, linked from the release job's summary, which also means it can no longer fail the release. The `publish-openvsx` job holds `actions: write` and nothing else, and `publish-openvsx.yml` holds `id-token: write`. `workflow_call` was removed from it so the failing path cannot be reintroduced by accident.
- **Alpine Linux (musl) targets, `alpine-x64` and `alpine-arm64`.** VS Code reports Alpine hosts (Dev Containers, Remote SSH and WSL distributions based on Alpine) as separate targets and only installs a package whose target matches exactly, so none of the `linux-*` packages were installable there. Loading a glibc package on Alpine also fails, because `oxc-minify` ships only its glibc binding in them. `release.yml` now builds the two targets on the existing Linux runners with `npm ci --libc=musl`, drops the unused glibc `lightningcss` binding, and runs `scripts/verify-vsix-activation.mjs` inside a `node:20-alpine` container (new `--expect-libc` option, so the check cannot pass on a glibc host). `publish-openvsx.yml` requires at least six `.vsix` files so a backfill of an older release still works, and `AGENTS.md`, `CONTRIBUTING.md`, `docs/ARCHITECTURE.md` and the release runbook are updated. Nothing ships until the next release.
- **Test coverage reporting, local and in CI.** `npm run test:coverage` runs the suite with the `c8` that `@vscode/test-cli` already ships (no new dependency, no secret), prints a per-file table of lines, functions and branches for `src/**`, and writes `coverage/lcov.info`. `npm test` is unchanged. The extension runs from the webpack bundle, so the script first rebuilds it with `webpack --env coverage`, which points the source map at the real `src/**` paths; regular builds and the shipped source maps are untouched. In CI, only the Ubuntu job of [`test-vscode-stable.yml`](.github/workflows/test-vscode-stable.yml) reruns the suite with coverage and publishes the table in its job summary, as informational steps that cannot fail the job, with no threshold. The `coverage/` folder is excluded from git, the `.vsix`, ESLint, Prettier and markdownlint. See [`docs/TESTING-GUIDE.md`](docs/TESTING-GUIDE.md#test-coverage).
- **The documentation site is now a user guide.** New pages for [installing](docs/INSTALL.md) (Marketplace, Open VSX, and a downloaded `.vsix` file), a [quick start](docs/QUICK-START.md), [commands and shortcuts](docs/COMMANDS-AND-SHORTCUTS.md) for each operating system, [configuration](docs/CONFIGURATION.md), [examples](docs/EXAMPLES.md) with measured sizes, an [FAQ](docs/FAQ.md) and [troubleshooting and bug reporting](docs/TROUBLESHOOTING.md). The home page leads with a three-step start and an Install button. The architecture, testing and internationalization pages moved to a separate "For contributors" group ([#254](https://github.com/miguelcolmenares/css-js-minifier/issues/254)).

### Changed

- The documentation site is upgraded to docs-sitekit 0.2.4, and a shared link to it now shows a picture: `site.image` names `/social.png`, a 1200 by 630 card that the docs workflow draws with [social-card-action](https://github.com/miguelcolmenares/social-card-action), so the pages have `og:image`, `twitter:image` and a large Twitter card.
- **The documentation site is upgraded to docs-sitekit 0.2.3.** The footer line no longer shows the copyright sign and the year, the search button is named `Search`, the two sidebar landmarks have names, and the generated code has fewer CodeQL alerts. The "Built with" credit links to the kit's own site.
- **CI skips work a change cannot affect.** The `test-vscode-minimum`, `test-vscode-stable` and `test-vscode-insiders` workflows now run on pull requests only when code or test inputs change, so Markdown-only PRs no longer start them. The Insiders workflow also runs daily on a schedule, and a new push to a PR cancels the superseded run. The required checks are unchanged.
- **Minimum VS Code version raised to `1.144.0`** to match the `@types/vscode` bump to `^1.144.0`. `vsce` refuses to package when `@types/vscode` is newer than `engines.vscode`: it exits 1 with `@types/vscode ^1.144.0 greater than engines.vscode ^1.140.0`, which failed all six platform builds. The `test-vscode-minimum` workflow, the `VSCODE_VERSION` pin in [`.github/workflows/master.yml`](.github/workflows/master.yml), the `VSCODE_VERSION` fallback in [`.vscode-test.mjs`](.vscode-test.mjs), the README badge and `CONTRIBUTING.md` now all reference `1.144.0`. Users still on 1.140 through 1.143 stop receiving updates until they upgrade.
- **README badges reduced to the ones that carry signal.** The license badge (GitHub and the Marketplace already show it) and the VS Code Insiders badge (an early warning for maintainers, not a support promise) are gone. A static platform badge is new: Windows, macOS and Linux (glibc only, no Alpine/musl), x64 and arm64. The Minimum and Stable compatibility notes now say they are tested on macOS, Ubuntu and Windows instead of "all platforms". The Insiders workflow still runs and is now described in [`CONTRIBUTING.md`](CONTRIBUTING.md#cross-platform-validation).
- **The documentation site has a menu for visitors.** The header and the phone menu now list Docs, Examples, Help and Contributors, in that order, instead of Docs and Changelog. The Changelog stays in the footer, and the footer also links the [Open VSX](https://open-vsx.org/extension/miguel-colmenares/css-js-minifier) listing next to the VS Code Marketplace one ([#273](https://github.com/miguelcolmenares/css-js-minifier/issues/273)).

### Fixed

- **The Dependabot auto-merge workflow waits for the minimum-version workflow again.** `auto-merge-dependabot.yml` listed it as `Test VS Code Minimum (1.109.0)`, a name that stopped matching when the minimum moved to 1.110.0, so that trigger never fired. The workflow is now named `Test VS Code Minimum`, without a version, so a bump of the minimum VS Code version no longer breaks the match ([#247](https://github.com/miguelcolmenares/css-js-minifier/issues/247)).
- **The Dependabot auto-merge workflow merges a PR when its last check finishes, and leaves major updates for a human** ([#260](https://github.com/miguelcolmenares/css-js-minifier/issues/260)). It only listened to four workflows, so a PR whose slowest workflow was the release build (`Build & Release`) or CodeQL was never re-evaluated, and 10 of the last 15 Dependabot PRs were merged by hand. `auto-merge-dependabot.yml` now runs when any of the seven workflows that run on a pull request completes, so whichever finishes last triggers it. The PR is matched by head branch and sha, a `mergeable_state` of `unknown` is retried, a PR with checks still running is left alone quietly, one with a failed check is never merged, and a `concurrency` group per PR stops two completions from merging at once. The rule is unchanged for minor and patch updates (squash-merge only when every check is green, author `dependabot[bot]`). A major update, or a group that contains one, is never auto-merged: the job logs that it is waiting for human review and ends successfully, and a PR whose update type cannot be read is left alone too. A new `workflow_dispatch` entry with `pr_number` and `dry_run` (default on) reports what the job would do for a given PR. The typo in the `dependabot.yml` comment is fixed.
- **`master` is tested again after a Dependabot PR is auto-merged** ([#267](https://github.com/miguelcolmenares/css-js-minifier/issues/267)). A merge made with the default `GITHUB_TOKEN` does not start the workflows that run on a `push` to `master`, so after an auto-merged PR nothing tested the new tip until the next human merge. `auto-merge-dependabot.yml` now dispatches `master.yml`, `test-vscode-minimum.yml` and `test-vscode-stable.yml` on `master` after a real merge (and `docs.yml` when the PR changed `site/**`, `docs/**`, `examples/**`, `README.md` or `CHANGELOG.md`), using `workflow_dispatch`, the one event that token may start. The job gets `actions: write` and nothing else new. The dispatch is skipped when `master` has already moved past the merge commit, and a failed dispatch logs a warning without failing the job. Those three workflows gained a `workflow_dispatch` trigger; no job was renamed, so the required checks are unchanged. The Insiders workflow is left to its daily run. A run started this way shows `github-actions[bot]` as the actor.
- **Workspace capabilities are declared, and `Minify and Save as New File` no longer assumes the local `file:` scheme** ([#243](https://github.com/miguelcolmenares/css-js-minifier/issues/243)). The new file's URI is now built from the source document's own URI (same scheme and authority, new file name) instead of `Uri.file(...)`, so in a virtual workspace such as a GitHub repository opened without cloning the file is written next to the source and not to a wrong local path; behaviour in a local workspace is unchanged. The manifest now sets `capabilities.virtualWorkspaces: true` and `capabilities.untrustedWorkspaces: "limited"`: in Restricted Mode the workspace-level values of `minifyOnSave`, `minifyInNewFile` and `minifiedNewFilePrefix` are ignored (only user settings apply), because `minifiedNewFilePrefix` is inserted into the target path and a workspace could otherwise point the written file outside its folder. The new capability description is translated in all seven `package.nls` files.
- **Minify and Save as New File no longer overwrites the original for `.mjs`, `.cjs` and uppercase extensions.** The new name was built with a regex that only matched a lowercase `.css` or `.js`, so for any other name (`.mjs`, `.cjs`, `.JS`, `.CSS`, or no extension) the name came back unchanged and the minified text replaced the source. The prefix is now inserted before the last extension, whatever it is and in any letter case (`a.mjs` becomes `a.min.mjs`, `A.CSS` becomes `A.min.CSS`); a name with no extension or only a leading dot gets the prefix at the end (`Makefile.min`). `saveAsNewFile` also refuses to write when the new file resolves to the same URI as the source and shows an error (new message, translated in all seven languages), so no future name can collide with the original. The FAQ no longer needs its `.mjs` and `.cjs` workaround ([#255](https://github.com/miguelcolmenares/css-js-minifier/issues/255)).
- **`minifiedNewFilePrefix` is now validated before any file is written** ([#259](https://github.com/miguelcolmenares/css-js-minifier/issues/259)). The `enum` in `package.json` only drives the Settings UI, so a value written by hand in `settings.json` reached the file name unchecked: `/../../escaped` wrote the new file one folder above the source, `a/b` created new folders, an empty string made **Minify and Save as New File** minify the original in place (the overwrite guard of #255 was never reached), and a NUL character failed with a raw Node error. Both the command and minify on save with `minifyInNewFile` now accept only 1 to 32 characters of letters, digits, `.`, `-` and `_` without `..`; this keeps every value of the Settings UI and custom suffixes such as `.mini` working. Any other value writes nothing, leaves the original untouched and shows an error that names the setting and the value (new message, translated in all seven languages), with no silent fallback to `.min`. Minify on save shows the error once per session per value instead of on every save. [`docs/CONFIGURATION.md`](docs/CONFIGURATION.md) lists the accepted values.
- **A docs pull request's `Build docs` check is no longer cancelled by unrelated runs.** [`docs.yml`](.github/workflows/docs.yml) put the whole workflow in one `pages` concurrency group, so a build competed with deploys and with builds on other branches, and GitHub replaces a queued run with a newer one even when `cancel-in-progress` is false. That is how the check on the pull request for [#254](https://github.com/miguelcolmenares/css-js-minifier/issues/254) ended up `cancelled`. Now only the `Deploy to GitHub Pages` job holds the `pages` group, so deployments stay serialized and are never cancelled mid-way, while `Build docs` has its own group: one per pull request (a newer push to the same PR supersedes the older run) and one per run for pushes to `master` and manual dispatches, so those are never dropped. The workflow and job names are unchanged ([#261](https://github.com/miguelcolmenares/css-js-minifier/issues/261)).

### Security

- **`minimatch` is 11.0.5 in the development dependencies.** Versions 7.0.0 to 11.0.0 allow a denial of service through glob parts amplification (GHSA-g3hv-75wg-m249, patched in 11.0.1). An `overrides` entry in `package.json` moves the 10.x and 9.x copies that `eslint`, `glob` and the test tooling pull in to 11.0.5. It is a development dependency only, so the shipped package does not change.

## [1.3.4] - 2026-10-28

### Added

- **A documentation site** built with [docs-sitekit](https://github.com/miguelcolmenares/docs-sitekit) from `docs/` and this changelog, published to GitHub Pages by `docs.yml` on changes to `master`. It lives in `site/`, which is excluded from the `.vsix` and from the Markdown lint.

### Changed

- **`tsconfig.json` sets `skipLibCheck`.** `@types/sinon` 22.0.1 imports `@sinonjs/fake-timers`, which ships no declaration file, so `tsc` stopped inside `node_modules`. Our own code is still fully checked. Also bumped `@types/sinon` to 22.0.1 and `webpack` to 5.112.2.
- **The minimum VS Code version policy is documented** in [`AGENTS.md`](AGENTS.md#minimum-vs-code-version-policy): `engines.vscode` follows `@types/vscode`, and every file that carries the version is listed, so the next Dependabot bump does not fail the six platform builds again.
- **Workflows pin `ubuntu-26.04` instead of `ubuntu-latest`.** GitHub moves the `ubuntu-latest` label to Ubuntu 26.04 from 2026-10-19 (see [runner-images#14748](https://github.com/actions/runner-images/issues/14748)), rolling out over several weeks, so jobs would have flipped images at an unpredictable moment. Pinning makes the switch happen in a reviewed PR instead. The required `Test on ubuntu-latest` check keeps its name through an explicit label in [`master.yml`](.github/workflows/master.yml), so the `Protect master` ruleset needs no change. `ubuntu-24.04-arm` is untouched.
- **Markdown is linted by [markdownlint-cli2](https://github.com/DavidAnson/markdownlint-cli2) and no longer reformatted by Prettier.** `*.md` moves to `.prettierignore`: Prettier rewrites code spans and fenced content whose exact whitespace is the subject of the surrounding sentence — the issue templates document GitHub's title prefixes as `` `[Bug]: ` ``, where the trailing space is literal. `.markdownlint-cli2.jsonc` disables the rules whose `--fix` would silently change meaning (`MD029` renumbering, `MD007` re-indenting, `MD038` code-span spaces, `MD028` adjacent callouts) and records why for each. 208 findings across the 16 tracked files were resolved — 197 structural ones (blank lines around headings, lists and fences) applied with `--fix` and verified content-free by `git diff -w`, plus 11 untagged fences given an explicit `text` language.
- **`format:check` and `lint:md` now run in CI.** Neither had anywhere to run: `npm test` invokes ESLint through `pretest`, but `format:check` was never wired into a workflow at all — which is how three Markdown files sat unformatted without anyone finding out. A single `quality` job in [`master.yml`](.github/workflows/master.yml) runs both once on Ubuntu rather than three times across the OS matrix, and the Husky `pre-commit` hook gains the Markdown check alongside the existing ESLint one.

- **Minimum VS Code version raised to `1.140.0`** to match the `@types/vscode` bump to `^1.140.0`. `vsce` refuses to package when `@types/vscode` is newer than `engines.vscode`: it exits 1 with `@types/vscode ^1.140.0 greater than engines.vscode ^1.138.0`, which failed all six platform builds. The `test-vscode-minimum` workflow, the `VSCODE_VERSION` pin in [`.github/workflows/master.yml`](.github/workflows/master.yml), the `VSCODE_VERSION` fallback in [`.vscode-test.mjs`](.vscode-test.mjs), the README badge and `CONTRIBUTING.md` now all reference `1.140.0`. Note this raises the floor to a recent stable line (1.140.x at time of writing), so users still on 1.138 or 1.139 stop receiving updates until they upgrade. The floor moved four times within this unreleased cycle, 1.125.0 → 1.134.0 → 1.136.0 → 1.138.0 → 1.140.0, and only the final value is recorded, since nothing shipped in between.
- **Bumped `@vscode/test-electron` from `^3.0.0` to `^3.1.0`** and restored `macos-latest` to the Insiders CI matrix in [`.github/workflows/test-vscode-insiders.yml`](.github/workflows/test-vscode-insiders.yml). v3.0.0 could not spawn Electron on darwin-arm64 after downloading the Insiders build (`ENOENT` on `Visual Studio Code - Insiders.app/Contents/MacOS/Electron`) because VS Code 1.110+ renamed that binary to `Code - Insiders` and — from 2026-07-20 — no longer shipped a compatibility symlink. The macOS runner was temporarily removed from the Insiders matrix as a stop-gap. v3.1.0 ships the upstream fix ([microsoft/vscode-test#350](https://github.com/microsoft/vscode-test/pull/350), authored by the maintainer of this extension, closing [microsoft/vscode-test#348](https://github.com/microsoft/vscode-test/issues/348) and [microsoft/vscode-test#349](https://github.com/microsoft/vscode-test/issues/349)): the executable is now resolved via `CFBundleExecutable` in `Info.plist`, with a tier-2 sole-regular-file scan of `Contents/MacOS/` and a legacy `Electron` fallback. macOS Insiders coverage is restored.
- **Documentation**: Migrated all TypeScript doc comments from JSDoc to the [TSDoc](https://tsdoc.org/) standard ([#182](https://github.com/miguelcolmenares/css-js-minifier/issues/182))
  - Removed redundant `{type}` annotations from `@param` and `@returns` (TypeScript provides these)
  - Removed non-standard tags (`@fileoverview`, `@function`, `@async`, `@interface`, `@enum`, `@module`)
  - Converted module-level docs to `@packageDocumentation`
  - Moved `@sideEffects` content into `@remarks` sections
  - Added `eslint-plugin-tsdoc` with `tsdoc/syntax: "error"` rule for CI enforcement
  - Created `tsdoc.json` with custom block tags (`@since`, `@version`, `@author`)

### Security

- Closed 6 more Dependabot alerts on transitive **dev-only** dependencies (`re2js` → 2.8.7 through an override, because `markdownlint` pins 2.8.6 exactly, `serialize-javascript` → 7.1.4, `fast-uri` → 3.1.9). None of them ships in the extension.
- Closed 6 Dependabot alerts on transitive **dev-only** dependencies reached through the Markdown tooling and `@vscode/l10n-dev`: `markdown-it` → 14.3.3 / 15.0.3 ([GHSA-gfr2-rv44-r23c](https://github.com/advisories/GHSA-gfr2-rv44-r23c), [GHSA-vfgh-jcmw-g37q](https://github.com/advisories/GHSA-vfgh-jcmw-g37q), [GHSA-r7fv-28h4-cvq7](https://github.com/advisories/GHSA-r7fv-28h4-cvq7); quadratic-time rendering and parsing), `smol-toml` → 1.9.1 ([GHSA-r4xh-jqrq-34v2](https://github.com/advisories/GHSA-r4xh-jqrq-34v2)) and `katex` → 0.18.x ([GHSA-238p-pmpm-9mq7](https://github.com/advisories/GHSA-238p-pmpm-9mq7)). Bumping `markdownlint-cli2` to `^0.24.0` brings in the first two; `katex` needed an `overrides` entry because `micromark-extension-math` pins it to `^0.16.0`, a range with no patched release. The shipped production bundle (`dist/extension.js` = `lightningcss` + `oxc-minify`) is unaffected.
- Applied non-breaking `npm audit fix` to close 2 HIGH-severity alerts on transitive **dev-only** dependencies: `js-yaml` → 4.3.1 ([GHSA-5p4m-2wfm-xmqj](https://github.com/advisories/GHSA-5p4m-2wfm-xmqj), quadratic CPU consumption in `!!omap` resolution, reached via `eslint`, `mocha` and `webpack-cli`) and `brace-expansion` → 1.1.18/2.1.4/5.0.9 ([GHSA-mh99-v99m-4gvg](https://github.com/advisories/GHSA-mh99-v99m-4gvg), [GHSA-rgw5-rvv9-x895](https://github.com/advisories/GHSA-rgw5-rvv9-x895)). Only `package-lock.json` changed; the shipped production bundle (`dist/extension.js` = `lightningcss` + `oxc-minify`) is unaffected. Remaining 3 LOW alerts (`jsdiff` via `mocha` via `@vscode/test-cli`) still require a breaking downgrade to `mocha@11.3.0` and stay deferred.

## [1.3.3] - 2026-07-22

### Fixed

- **CRITICAL: Extension activation on Linux, Windows, and Intel Mac** ([#176](https://github.com/miguelcolmenares/css-js-minifier/issues/176), also root-causes [#118](https://github.com/miguelcolmenares/css-js-minifier/issues/118))
  - Since v1.3.0 the published `.vsix` on the Marketplace only bundled the `darwin-arm64` native bindings for `lightningcss` and `oxc-minify` (the two build platforms the maintainer used), and never bundled `detect-libc` (a runtime dependency of `lightningcss` on Linux). Every user on a non-Apple-Silicon machine hit `require('lightningcss') → Cannot find module 'detect-libc'` or `require('oxc-minify') → Cannot find native binding` during extension activation. Because both libraries are eagerly `require()`d at the top of `src/services/strategies/local*Minifier.ts`, the activation function threw before it could register any command — VS Code then reported "command not found" for every menu / keybinding invocation. This was silent (no toast, no error dialog); users had to open the Extension Host log to see anything.
  - The fix has two parts: (1) `detect-libc` is now declared as a direct `dependencies` entry in `package.json` and explicitly whitelisted in `.vscodeignore`, so `vsce` bundles it into every `.vsix`; and (2) the release pipeline moved from a single "universal" build produced on the maintainer's laptop to a per-platform build matrix that runs on GitHub Actions native runners (`macos-15-intel`, `macos-latest`, `ubuntu-latest`, `ubuntu-24.04-arm`, `windows-latest`, `windows-11-arm`). On each runner `npm ci` naturally installs the correct native `optionalDependencies` for that platform, `vsce package --target <t>` produces a platform-tagged `.vsix`, and a new `scripts/verify-vsix-activation.mjs` smoke test extracts the archive and confirms `require('lightningcss').transform(...)` and `require('oxc-minify').minifySync(...)` both work before uploading the artifact.
  - Also invalidates the previous root-cause attribution for #118 (the `navigator` global / `PendingMigrationError` hypothesis, which was Copilot speculation quoted by the reporter, not a verified diagnosis). Docker `linux/amd64` reproduction against a v1.3.2 `.vsix` produced the exact "cannot find module" errors documented above — matching #118's symptoms of silent activation failure and forced downgrade to v1.1.0.

### Fixed (continued from earlier drafts of 1.3.3)

- **Fix "command not found" and hangs on unsaved (untitled) documents** ([#145](https://github.com/miguelcolmenares/css-js-minifier/issues/145))
  - `extension.minify` no longer calls `document.save()` on untitled documents — this previously triggered a blocking "Save As" dialog that made the command appear broken. Minified content is now applied to the editor buffer, letting the user decide when to save.
  - `extension.minifyInNewFile` now detects untitled documents and shows a clear, localized error asking the user to save the file first, instead of throwing a cryptic `EROFS: read-only file system` error when attempting to write `/Untitled-1`.
  - Extension activation was refactored to register commands **synchronously** at the top of `activate()`. This eliminates a race condition where a fast user action could invoke a command before it was registered, surfacing as "command 'extension.minifyInNewFile' not found".

- **Fix runtime translations always displaying in English regardless of the user's display language** ([#169](https://github.com/miguelcolmenares/css-js-minifier/issues/169))
  - Migrated the entire runtime i18n layer to VS Code's canonical `vscode.l10n` pattern: every `t()` call site now passes the **English source string** as its first argument (e.g., `t("File type '{0}' is not supported...", type)`) instead of a symbolic dotted key. VS Code returns the source string as-is when running under the default English locale and looks it up in `bundle.l10n.<locale>.json` for every other language — matching the [official VS Code l10n sample](https://github.com/microsoft/vscode-extension-samples/tree/main/l10n-sample). The previous implementation never called `vscode.l10n.t()` at all — it always resolved keys against an in-memory English bundle — so users running VS Code in Spanish, French, German, Portuguese, Japanese, or Chinese saw every runtime message (validation errors, success notifications, exception dialogs) in English despite the shipped translation bundles.
  - Simplified `src/utils/l10nHelper.ts` down to a one-line delegate around `vscode.l10n.t(message, ...args)` and removed the activation-time `initializeEnglishFallback()` preload. There is intentionally no `bundle.l10n.en.json` — English lives in the source code, as the l10n sample recommends.
  - Regenerated every `l10n/bundle.l10n.<locale>.json` (es, fr, de, pt-br, ja, zh-cn) so that keys are the English source strings and values are the localized translations. Translations themselves are preserved verbatim; only the keys changed. `l10n/bundle.l10n.json` is now an identity map suitable for `@vscode/l10n-dev` tooling.
  - Removed the dead debug helper `getL10nStatus()` and the now-obsolete "raw translation key" fallback assertions in `src/test/extension.test.ts`.
  - Cleaned up `activationEvents` in `package.json`: removed the auto-generated `onCommand:*` entries (deprecated since VS Code 1.74) and the invalid `onSaveTextDocument`, leaving only `onLanguage:css` and `onLanguage:javascript`.

- **Fix `minifyOnSave` failing silently on the first save after VS Code startup** ([#168](https://github.com/miguelcolmenares/css-js-minifier/issues/168))
  - The pre-1.3.3 `activationEvents` list did not include `onLanguage:css` or `onLanguage:javascript`, and its `onSaveTextDocument` entry was not a valid activation event (VS Code silently ignored it). As a result the extension did not activate when a user opened a CSS or JS file, and the `workspace.onDidSaveTextDocument` listener registered inside `activate()` did not exist by the time the first save fired. The workaround was to run the `Minify` command once from the Command Palette to force activation.
  - Fixed as an incidental result of the `activationEvents` cleanup shipped with #169 — opening a `.css` or `.js` file now correctly activates the extension before the user can save.
  - Added a dedicated regression suite `src/test/activation.test.ts` (`Activation Events (regression guard for #168)`) that fails CI if either `onLanguage:css` or `onLanguage:javascript` is removed from `package.json`, or if the invalid `onSaveTextDocument` / deprecated `onCommand:*` entries are re-added.

### Added

- New i18n key `"Please save the file to disk before using 'Minify and Save as New File'. The new minified file needs an existing location to be created next to."` across all 6 non-English bundles (es, fr, de, pt-br, ja, zh-cn) to cover the untitled-document guard added in #145.
- New **Runtime Localization (`vscode.l10n`)** test suite in `src/test/i18n.test.ts` that guards against issue #169 regressing:
  - Asserts `t()` returns real interpolated text (never a raw translation key) for every known bundle entry.
  - Verifies placeholder interpolation (`{0}`, `{1}`, …) is preserved end-to-end.
  - Compares `vscode.l10n.bundle` against the shipped `bundle.l10n.<locale>.json` when running under a non-English locale.
  - Detects accidental "translation bundle is a copy of English" regressions.
- `.vscode-test.mjs` now honors `VSCODE_LOCALE=<lang>` and forwards it as `--locale` to the test VS Code instance, enabling locale-specific test runs (`VSCODE_LOCALE=es npm test`, `VSCODE_LOCALE=qps-ploc npm test`, …). See [`docs/INTERNATIONALIZATION.md`](docs/INTERNATIONALIZATION.md#testing-under-a-specific-locale).
- **Standalone Marketplace PAT verification workflow** (`.github/workflows/verify-marketplace-auth.yml`, removed when publishing moved to trusted publishing) — a `workflow_dispatch` job that runs `vsce verify-pat miguel-colmenares` and reports the result in the workflow summary. Lets the maintainer confirm at any time that `VSCE_PAT` is present, unexpired, correctly scoped to `Marketplace (Manage)` for all accessible organizations, and matches the target publisher — without publishing anything or burning a version number. The full release workflow's `preflight` job runs the same check, so this standalone workflow is a lightweight smoke test to run after rotating the PAT.
- **Local Git hooks via Husky v9** (`.husky/pre-commit`, `.husky/commit-msg`, `.husky/pre-push`, installed automatically on `npm ci` through the new `prepare` script):
  - `pre-commit` runs `npm run lint` on `src/**`, and — when the commit modifies `package.json` `version` — requires `CHANGELOG.md` to be staged in the same commit with a matching `## [X.Y.Z]` heading. Mirrors the release workflow's preflight regex exactly, so a bump commit that passes locally is guaranteed to pass in CI.
  - `commit-msg` enforces Conventional Commits format (`feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `revert`) on the subject line, with auto-passthrough for `Merge …`, `Revert …`, `fixup! …`, and `squash! …` messages.
  - `pre-push` refuses to push any `refs/tags/v*`. Release tags must originate from the workflow — this prevents a maintainer from accidentally pushing a `v*` tag from their laptop and bypassing the PAT preflight check.
- **New `CONTRIBUTING.md`** — contributor onboarding covering local setup (Node 20+, npm 10+, VS Code 1.125+), development workflow with the VS Code watch tasks, expectations around cross-platform testing (the 6-platform CI matrix handles it, contributors do not need to own six machines), PR checklist, and a brief pointer to the maintainer-only release process.
- **New `AGENTS.md`** — agent-oriented reference covering the release invariants (tag immutability + PAT expiration), the dispatch-driven pipeline diagram, the git-hook table with escape hatches, an explanation of why no `pre-tag` or `pre-release` hook exists (Git does not dispatch one; `pre-commit` bump check + `pre-push` tag rejection cover the same ground), the cross-platform CI matrix, and a common-operations cheat sheet.
- **New "Release Flow" and "Local Git Hooks (Husky)" sections in [`.github/copilot-instructions.md`](.github/copilot-instructions.md)** — documents the new workflow-driven release flow and the Husky hook policy so AI agents working in this repository operate under the same constraints as human maintainers.
- **Branch protection ruleset for `master` (`Protect master`, id `19564892`)** — new repository ruleset that requires every change to `master` to arrive via pull request, blocks force-pushes and deletion, and gates merges on four status checks (`Test on ubuntu-latest`, `Test on macos-latest`, `Test on windows-latest`, `Analyze (javascript-typescript)` from CodeQL). `bypass_actors` is empty, so the protection applies to the owner as well — direct `git push origin master` is refused for everyone. The four required checks are the ones that always run on every PR to `master` regardless of the paths touched, so docs-only PRs are never blocked by "waiting for a check that never triggered". See [`AGENTS.md → Branch protection`](AGENTS.md#branch-protection-master) for the full rule-by-rule breakdown.

### Changed

- **Release process now produces six platform-specific `.vsix` files instead of a single "universal" build**, matching the [`vsce package --target <platform>` guidance from the VS Code Extension API docs](https://code.visualstudio.com/api/working-with-extensions/publishing-extension#platformspecific-extensions). Each `.vsix` is built on its own native GitHub Actions runner and attached to the corresponding GitHub Release automatically by [`.github/workflows/release.yml`](.github/workflows/release.yml). Marketplace serves each user the artifact matching their OS/CPU — no more accidental "one platform's bindings ship to everyone" (see the Fixed entry for #176).
- **Marketplace publishing is now fully automated via `workflow_dispatch`.** The old "push a `v*` tag → CI publishes" model was replaced by a dispatched release workflow whose first job (`preflight`) validates that the requested version matches `package.json` on `master`, that `CHANGELOG.md` has a corresponding `## [X.Y.Z]` heading, that no tag with the same name already exists, and — critically — that the `VSCE_PAT` secret is still valid via `vsce verify-pat miguel-colmenares` **before any tag or GitHub Release is created**. Only if preflight and the 6-platform build matrix both succeed does a subsequent job create the annotated tag, push it, cut the GitHub Release, and finally run `vsce publish --packagePath dist/*.vsix`. Combined with the repository's `refs/tags/v*` immutability ruleset (blocks `deletion` and `non_fast_forward`), this makes it impossible to burn a version number on GitHub while failing to reach the Marketplace when the Azure DevOps PAT silently expires. The full runbook is in [`.github/instructions/publish-update-extension.instructions.md`](.github/instructions/publish-update-extension.instructions.md).
- Rewrote the "Overview", "Runtime Message Bundles", "Runtime Bundle Keys", "Message Interpolation", "Implementation Details", "Translation Pattern", and "Adding a New Language" sections of [`docs/INTERNATIONALIZATION.md`](docs/INTERNATIONALIZATION.md) to describe the canonical `vscode.l10n` flow (English-as-key), replace outdated `import * as l10n from '@vscode/l10n'` examples with the correct `import { t } from '../utils/l10nHelper'` pattern, and add a new "Testing Under a Specific Locale" guide.

### Removed

- Removed the legacy pre-test `sleep 20` step and the `TEST_DELAY_MS` / `MAX_RETRIES` environment variables from every `.github/workflows/test-vscode-*.yml` workflow (`master.yml`, `test-vscode-stable.yml`, `test-vscode-insiders.yml`, `test-vscode-minimum.yml`). These existed to throttle requests against the Toptal minification API, which was removed in v1.3.0 when minification moved fully local via LightningCSS and oxc-minify.
- Removed the corresponding rate-limit legacy constants (`TEST_DELAY_MS`, `MAX_RETRIES`, `SUITE_DELAY_MS`, `CONFIG_TEST_DELAY_MS`) from `RATE_LIMIT_CONFIG` in `src/test/extension.test.ts`, along with the four `afterEach(delayBetweenTests())` hooks and the two 30-second `beforeAll` "avoid API rate limiting" waits in the `CSS nth-child` and `Keybinding` test suites. The remaining entries are legitimate UI, filesystem, and Windows-CI stability waits. Total test-suite runtime dropped by roughly one minute.

### Security

- Applied non-breaking `npm audit fix` to close 6 HIGH-severity Dependabot alerts on transitive **dev-only** dependencies (`fast-uri` → 3.1.3/3.1.4, `linkify-it` → 5.0.2, `brace-expansion` → 1.1.16/2.1.2/5.0.7). Only `package-lock.json` changed; the shipped production bundle (`dist/extension.js` = `lightningcss` + `oxc-minify`) is unaffected. Remaining 3 LOW alerts (`jsdiff` via `mocha` via `@vscode/test-cli`) require a breaking upgrade to `mocha@12` and are deferred to a follow-up PR.

## [1.3.2] - 2026-07-08

### Fixed

- **Fix commands not found when invoked from context menu or explorer** ([#145](https://github.com/miguelcolmenares/css-js-minifier/issues/145))
  - Added `onCommand:extension.minify` and `onCommand:extension.minifyInNewFile` to `activationEvents` in `package.json`
  - Extension now activates correctly when commands are invoked without a prior save event

### Added

- **File explorer context menu support** ([#145](https://github.com/miguelcolmenares/css-js-minifier/issues/145))
  - Commands now accept a `uri` parameter, enabling minification directly from the file explorer
  - New `resolveTargetDocument()` helper resolves the target document from explorer URI or active editor
  - New i18n key `commands.openFile.failed` across all 7 supported languages

### Changed

- **Minimum VS Code version raised to 1.125.0** to match `@types/vscode` dependency
- Updated `test-vscode-minimum` workflow to test against VS Code 1.125.0
- Added `permissions: contents: read` to `test-vscode-minimum` workflow for security hardening

## [1.3.1] - 2026-04-28

### Fixed

- **Fix extension activation failure on VS Code 1.101+** ([#118](https://github.com/miguelcolmenares/css-js-minifier/issues/118))
  - Updated `oxc-minify` from v0.127.0 to v0.128.0 to resolve `PendingMigrationError: navigator is now a global in nodejs`
  - VS Code 1.101 introduced Electron 35 / Node.js 22 which adds `navigator` as a global, breaking extensions that use it for web environment detection

### Added

- **Output Channel for structured logging** ([#118](https://github.com/miguelcolmenares/css-js-minifier/issues/118))
  - Extension now logs activation status to the "CSS & JS Minifier" Output panel
  - Shows detailed error messages and stack traces when activation fails
  - Users can diagnose issues via Output panel instead of silent failures

### Changed

- **Minimum VS Code version raised to 1.116.0** to match `@types/vscode` dependency
- Updated `test-vscode-minimum` workflow to test against VS Code 1.116.0
- Improved activation error handling with user-friendly messages directing to the Output panel

## [1.3.0] - 2026-04-09

### Added

- **Support for `@starting-style` CSS at-rule** ([#104](https://github.com/miguelcolmenares/css-js-minifier/issues/104))
  - CSS entry animations now work correctly after minification
  - Full support for modern CSS features like CSS Nesting, Color Level 5, and more
- New test fixture for `@starting-style` validation
- **Local JavaScript minification using oxc-minify** ([#108](https://github.com/miguelcolmenares/css-js-minifier/issues/108))
  - Replaced remote Toptal API with local oxc-minify library (Rust-based, from Oxc/Voidzero ecosystem)
  - Fully offline JavaScript minification — no network or API dependency required
  - Features: variable mangling, dead code elimination, constant folding, statement joining
  - New translation key `minificationService.error.jsLocal` across all 7 languages

### Changed

- **Migrated CSS minification from clean-css to LightningCSS**
  - ~60x faster CSS minification (Rust-based parser)
  - Better support for modern CSS specifications
  - Smaller output sizes with smarter optimizations
  - Maintained offline minification capability (no network required)
- **Migrated JS minification from Toptal API to oxc-minify**
  - No network required — works completely offline
  - No file size limit or rate limiting
  - Synchronous API via `minifySync()` for fast processing
- Updated tsconfig.json to include Node.js types explicitly

### Fixed

- **`@starting-style` at-rule was being stripped during minification** ([#104](https://github.com/miguelcolmenares/css-js-minifier/issues/104))
  - This was a limitation of clean-css which had the fix merged but never released
  - LightningCSS properly handles all modern CSS at-rules

### Removed

- Removed Toptal API dependency for JavaScript minification
- Removed `toptalApiMinifier.ts` strategy (replaced by `localJsMinifier.ts`)
- Removed `ApiConfig`, `HttpRequestConfig` types (no longer needed)
- Removed `TOPTAL_JS_API`, `HTTP_REQUEST_CONFIG`, `API_TIMEOUT_MS`, `MAX_FILE_SIZE_BYTES` constants

### Technical

- Replaced `clean-css` v5.3.3 with `lightningcss` v1.32.0
- Added `oxc-minify` as a production dependency
- Removed `@types/clean-css` dev dependency
- Removed `CLEAN_CSS_OPTIONS` constant (no longer needed)
- Updated `localCssMinifier.ts` to use LightningCSS `transform()` API
- Created `localJsMinifier.ts` with oxc-minify `minifySync()` API
- `minificationService.ts` is now fully synchronous
- Webpack externals configured for `oxc-minify`
- Bundle size may increase slightly due to native Rust binaries

## [1.2.0] - 2026-02-16

### Added

- **Local CSS Minification**: Replaced remote Toptal CSS API with local clean-css library
  - Uses clean-css v5.3.3 with Level 2 optimizations for aggressive yet safe minification
  - Provides offline CSS minification without requiring network access
  - Built-in statistics support (original size, minified size, efficiency percentage)
  - Includes removal of whitespace/comments, rule merging, shorthand optimization, and color optimization
  - New translation key `minificationService.error.cssLocal` across all 7 languages

### Changed

- **Hybrid Minification Architecture**: CSS uses local minification, JavaScript continues using Toptal API
- Updated README.md with new minification architecture documentation
- Extension description updated to reflect local CSS minification capability
- Bundle size increased from ~48KB to ~514KB (includes clean-css and source-map dependencies)

### Fixed

- Resolved CSS minification failures caused by Toptal API deprecation (502/503 errors, timeouts)

### Technical

- Added `clean-css` v5.3.3 as production dependency
- Added `@types/clean-css` v4.2.11 as development dependency
- New local CSS minifier strategy (`minifyCss()` in `services/strategies/localCssMinifier.ts`) integrated via the `minificationService` facade
- MIT license compatibility maintained

## [1.1.0] - 2025-10-17

### Added

- **Size Reduction Statistics**: Display percentage of size reduction and file sizes after minification
  - Shows original and minified file sizes in human-readable format (KB or B)
  - Calculates and displays percentage of size reduction
  - Handles edge cases (no reduction, same size files)
  - Works with both in-place minification and new file creation
- New configuration option: `showSizeReduction` (default: true)
  - Allows users to toggle size statistics display on/off
  - When disabled, shows traditional success messages
- **Internationalization (i18n) Support**: Full multi-language support for 7 languages
  - 🇺🇸 English (default)
  - 🇪🇸 Spanish
  - 🇫🇷 French
  - 🇩🇪 German
  - 🇧🇷 Portuguese (Brazilian)
  - 🇯🇵 Japanese
  - 🇨🇳 Chinese Simplified
- Runtime message bundles using @vscode/l10n package
- 17 internationalized runtime messages across all user notifications
- 13 internationalized configuration and command labels
- Comprehensive i18n test suite with 20+ tests
- i18n architecture documentation (docs/INTERNATIONALIZATION.md)
- VS Code task for running i18n tests separately
- Custom fallback l10n system with manual JSON loading for reliability
- Parameter substitution support for all translated messages
- Notification system optimization to prevent double notifications
- **Package Size Optimization**: Implemented aggressive optimization reducing package size by 96.8%
  - Extension package size reduced from ~1.46 MB to 47.37 KB
  - Excluded demo/documentation GIFs (~1.4 MB) via .vscodeignore optimization
  - Optimized icon.png with oxipng (41KB → 22KB, 46% reduction) while preserving quality
  - Maintained full functionality and complete 7-language i18n support
  - Added package optimization guidelines to developer documentation

### Changed

- All hardcoded user-facing strings replaced with l10n.t() calls
- Error messages now support parameter interpolation
- Success notifications now properly internationalized
- README updated with language support information
- **Optimized Extension Packaging**: Enhanced .vscodeignore configuration for minimal package size
  - Excluded heavy assets while preserving all user-facing functionality
  - Documented optimization workflow for future maintainers
  - Established package size monitoring practices

### Fixed

- **CSS nth-child Selector Minification**: ✅ **FULLY RESOLVED**
  - nth-child selectors now minify correctly with 41% size reduction
  - Comprehensive test coverage for complex nth-child patterns
  - Mathematical expressions, selector filtering, and complex combinations work perfectly

## [1.0.0] - 2025-10-16

### Added

- Complete modular architecture with separation of concerns
- Comprehensive JSDoc documentation across all modules
- Issue #5 resolution: autoOpenNewFile configuration option
- Issue #1 resolution: Enhanced error handling for CSS nth-child selectors
- Comprehensive test suite for all issues and configuration scenarios
- API timeout handling with Promise.race pattern (5000ms timeout)
- 5MB file size validation to prevent API errors
- Enhanced HTTP error handling with specific status code messages
- i18n documentation and translation maintenance guidelines

### Changed

- **BREAKING REFACTOR**: Restructured codebase into modular architecture
  - `src/commands/`: Command handlers and core business logic
  - `src/services/`: External API integration and file operations
  - `src/utils/`: Validation utilities and helper functions
- Comprehensive JSDoc documentation with practical examples for all functions
- Enhanced error handling with detailed user feedback
- Type safety improvements with interfaces and proper typing
- Reduced main extension file size by 63% (220→81 lines)
- Enhanced minification service with comprehensive error handling
- Improved file service with configuration-aware functionality
- Updated project documentation with modular architecture details

### Fixed

- Issue #5: Minify on save now respects minifyInNewFile configuration
- **CSS nth-child Selector Minification**: Previous architectural improvements resolved underlying API issues
- Timeout issues during API calls with proper Promise.race implementation
- Silent failures now show appropriate user error messages
- File size validation prevents 413 HTTP errors for large files
- Eliminated code duplication between minify commands
- Improved code reusability and maintainability
- Enhanced documentation standards across all modules

### Technical Improvements

- **Robust Timeout Handling**: Added 5000ms timeout for API calls with Promise.race pattern
  - Handles API responses observed up to 1100ms in performance testing
  - Specific error messages for timeout vs connectivity issues
  - Improved user experience with clear, actionable error feedback
  - Graceful degradation when external APIs are slow or unresponsive
- **Enhanced API Error Handling**: Comprehensive error handling based on updated Toptal API documentation
  - **File Size Validation**: Pre-request validation for 5MB maximum file size limit
  - **HTTP Status Code Handling**: Specific user messages for all API error codes (400, 405, 406, 413, 422, 429)
  - **JSON Error Parsing**: Extracts detailed error messages from API JSON responses when available
  - **Rate Limit Awareness**: Clear messaging when hitting 30 requests/minute limit
  - **Syntax Error Details**: Informative feedback for CSS/JavaScript syntax errors with precise error descriptions
- **Fixed Minify on Save**: Resolved issue where minify on save didn't respect `minifyInNewFile` configuration
  - Now properly creates new files when `minifyInNewFile: true` is set
  - Maintains in-place minification when `minifyInNewFile: false` (default behavior)
  - Respects all user configuration settings during auto-minification on save
- **New Configuration Option**: Added `autoOpenNewFile` setting to control file opening behavior
  - When `true` (default): Newly created minified files open automatically in editor
  - When `false`: Files are created silently without opening, reducing editor clutter
  - Addresses user request for less intrusive minification workflow
- Migrate to ESLint v9 flat config for better compatibility
- Optimize GitHub Actions cache strategy across all workflows
- Optimize CodeQL execution to run only on PRs and weekly schedule
- Standardize action versions to checkout@v5
- Enhanced test suite with automatic Sinon spy cleanup
- Updated error message validation in tests for new architecture
- Improve CI/CD efficiency and reduce resource usage
- Fix auto-merge workflow: Remove GitHub Actions approval restrictions

## [0.1.0] - 2024-06-29

### Added

- CSS and JavaScript minification using Toptal API
- Explorer context menu to minify css & js files
- Keyboard shortcuts for minify css & js files
- Prefix options for minified files (.min, -min, .compressed, etc.)
- File extension validation and content length validation before minifying
- Internazionalization support with Spanish translation
- Auto-minification on save (configurable)
- Test cases and comprehensive testing

### Fixed

- Update keybindings configuration to avoid conflicts with macOS default keybindings
- Demo images in README.md

### Changed

- Updated extension icon
- Updated README.md with new features and documentation
