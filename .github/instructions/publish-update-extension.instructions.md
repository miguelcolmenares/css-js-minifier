---
applyTo: '**'
---

# VS Code Extension Publishing Instructions

This document is the runbook for publishing updates to the CSS & JS Minifier extension on the Visual Studio Code Marketplace and on [Open VSX](https://open-vsx.org).

**As of v1.3.3 the entire release flow — build, tag, GitHub Release, Marketplace publish, Open VSX publish — is orchestrated from a single GitHub Actions workflow (`Build & Release`, `.github/workflows/release.yml`). There is no local `vsce publish` in the primary path anymore. See "Emergency procedures" at the end for the offline fallback.**

## Why this workflow-driven flow

Two hard constraints shape everything below:

1. **Tag immutability.** The repository ruleset on `refs/tags/v*` blocks deletion and force-push. Once a `v1.x.y` tag exists it is permanent, and any release tied to it is permanent too. This is a feature (immutable audit trail), but it means a mistake that pushes a bad tag burns that version number forever.

2. **The Marketplace policy can change without a commit to blame.** Publishing uses Marketplace trusted publishing. If the policy on the publisher is deleted, or no longer names this repository and workflow file, and nobody notices, a naïve "push tag → workflow publishes" flow would burn the tag on GitHub while failing to reach the Marketplace, leaving the two out of sync.

The preflight-first workflow solves both: the tag is created **from inside** the workflow, and only **after** the preflight confirms that the Marketplace still accepts this workflow. If the policy is broken, nothing gets created on GitHub, no version is burned, and the maintainer can repair the policy and re-run the workflow with the same version number.

## Prerequisites (one-time setup)

### 1. Marketplace: trusted publishing

The workflow publishes to the Visual Studio Marketplace with **trusted publishing**, over GitHub OIDC. There is **no token to create or rotate**, and no repository secret. This replaced the `VSCE_PAT` secret, because Microsoft retired global Azure DevOps Personal Access Tokens on 2026-12-01 ([announcement](https://devblogs.microsoft.com/devops/retirement-of-global-personal-access-tokens-in-azure-devops/)) and ours was a global one. The migration is tracked in [#180](https://github.com/miguelcolmenares/css-js-minifier/issues/180).

How it works: `vsce publish --oidc` asks GitHub Actions for an OIDC token whose audience is `marketplace.visualstudio.com`, and exchanges it at the Marketplace for a publishing credential that lives up to 15 minutes. The exchange only works when a policy on the publisher names this repository and this workflow file. `vsce` never falls back to a PAT if the exchange fails. Both `preflight` and `publish` in `release.yml` need `id-token: write` for this.

The policy is registered by the owner of the `miguel-colmenares` publisher, at <https://marketplace.visualstudio.com/manage/publishers/miguel-colmenares> → **Trusted Publishing** tab → **Create**:

| Field | Value |
| --- | --- |
| Provider | GitHub Actions |
| Repository owner | `miguelcolmenares` |
| Repository | `css-js-minifier` |
| Workflow | `release.yml` |

**The registered workflow filename is load-bearing.** The policy matches the workflow that runs the job, so it must stay `release.yml`. Do not rename that file, and do not move the `publish` job into another workflow, without creating a new policy first. For the same reason a separate workflow cannot be used to check the policy: it would present a different file name and be refused. The preflight in `release.yml` does that check.

The policy cannot be read back from the repository. If it is deleted, recreate it with the values above. The Trusted Publishing tab shows "Last used" for it, which is `Never` until the first release that publishes with it.

After the first release that publishes with trusted publishing has succeeded, delete the old `VSCE_PAT` repository secret.

### 2. Open VSX: namespace and trusted publishing

[Open VSX](https://open-vsx.org) is the registry used by VSCodium, Eclipse Theia, Gitpod and other VS Code forks. Publishing there is independent of the Marketplace and needs **no stored token**: `publish-openvsx.yml` uses Open VSX trusted publishing, which exchanges the run's OIDC ID token for a publishing token that lives a few minutes and is scoped to this one extension.

This setup is already done. It is recorded here because it cannot be read back from the repository:

1. An Eclipse account at <https://accounts.eclipse.org> whose "GitHub Username" field matches the GitHub account used to log in to open-vsx.org.
2. The **Publisher Agreement** signed at <https://open-vsx.org> (profile → **Log in with Eclipse**). It is separate from the Eclipse Contributor Agreement, and publishing fails without it.
3. The `miguel-colmenares` namespace, which must equal the `publisher` field in `package.json`, **case for case**, and whose ownership is verified. Ownership was claimed through [EclipseFdn/open-vsx.org](https://github.com/EclipseFdn/open-vsx.org) and granted on 2026-11-05; before that the extension was uploaded but stayed inactive and the public API answered 404 for it ([#240](https://github.com/miguelcolmenares/css-js-minifier/issues/240)).
4. A trusted publisher registered at open-vsx.org → Settings → **Trusted Publishers** (`/user-settings/trusted-publishers`): owner `miguelcolmenares`, repository `css-js-minifier`, workflow filename **`publish-openvsx.yml`**, no environment. Registrations cannot be edited, only deleted and recreated, and an extension may have only one.

**The registered workflow filename is load-bearing.** Open VSX matches the OIDC `workflow_ref` claim, which with `workflow_call` names the *calling* workflow. So `release.yml` starts `publish-openvsx.yml` with `gh workflow run` rather than calling it as a reusable workflow; a reusable call would present `release.yml` and be refused. Do not turn that dispatch back into a `uses:` call, and do not rename `publish-openvsx.yml` without recreating the registration first.

Nothing is checked in `preflight`, because there is no credential to check. If the publish fails, nothing is burned: the tag and the GitHub Release already exist, and `publish-openvsx.yml` can be dispatched again for the same version. `--skip-duplicate` makes the targets that already landed a no-op.

To verify the namespace and the extension at any time, without publishing:

```bash
curl -s https://open-vsx.org/api/miguel-colmenares | jq '.verified'
curl -s -o /dev/null -w '%{http_code}\n' https://open-vsx.org/api/miguel-colmenares/css-js-minifier
```

`true` and `200` mean the namespace is verified and the extension is active.

## Checking the Marketplace policy (without publishing)

There is no standalone workflow for this, because the policy is tied to `release.yml` (see above) and `vsce verify-pat` has no OIDC mode.

- The **preflight** job of `release.yml` does the check on every release. It asks GitHub for an OIDC token and exchanges it at the Marketplace, the first half of what `vsce publish --oidc` does, and stops before any upload. It runs before the tag is created, so a broken policy never burns a version.
- To look at the policy itself, open the **Trusted Publishing** tab of the publisher (link above) and compare it with the table in the prerequisites.

## The release runbook

### Step 1 — Prepare the release commit (on a feature branch → PR)

1. Bump the version in `package.json` following SemVer:
   - **PATCH** (1.3.**4**): bug fixes only, no user-visible feature changes.
   - **MINOR** (1.**4**.0): new features, backwards compatible.
   - **MAJOR** (**2**.0.0): breaking changes.
2. If `@types/vscode` was updated, keep `engines.vscode` in sync with it (`^1.X.Y` on both) and update the matching entry in `.github/workflows/test-vscode-minimum.yml` and `.vscode-test.mjs`. Keep the workflow name in `test-vscode-minimum.yml` as `Test VS Code Minimum`, without a version: `auto-merge-dependabot.yml` matches it by name.
3. Add a new entry at the top of `CHANGELOG.md` following the existing style: `## [X.Y.Z] - YYYY-MM-DD` with `### Added` / `### Fixed` / `### Changed` sections describing user-visible impact. **The release workflow verifies this entry exists before creating the tag** — a missing entry aborts the release.
4. Run the full local check:

   ```bash
   npm test
   npm run lint
   ```

5. Commit:

   ```bash
   git checkout -b chore/release-X.Y.Z
   git add package.json CHANGELOG.md
   git commit -m "chore: Release version X.Y.Z"
   git push -u origin chore/release-X.Y.Z
   gh pr create --title "chore: Release X.Y.Z" --base master | cat
   ```

6. Merge the PR (squash). The 8-target build matrix runs automatically on the PR because `package.json` is in the workflow's path filter.

### Step 2 — Check the Marketplace policy

Open the **Trusted Publishing** tab of the publisher (<https://marketplace.visualstudio.com/manage/publishers/miguel-colmenares>) and confirm that the policy is there and still names `miguelcolmenares/css-js-minifier` and `release.yml`. The preflight of the next step checks it again, so this is only a quick look.

### Step 3 — Trigger the release workflow

The release is dispatched manually with the version number as input. The version **must** match `package.json` on `master` exactly.

**Via the GitHub UI:**

1. Repository → **Actions** → **Build & Release** → **Run workflow**.
2. Branch: `master`.
3. `version`: the exact version from `package.json` (e.g. `1.3.5`), without the leading `v`.
4. **Run workflow**.

**Via the CLI:**

```bash
gh workflow run release.yml -f version=X.Y.Z
```

### Step 4 — Wait for the workflow to finish

The workflow runs these jobs in order:

1. **Preflight** (~1 min). Validates:
   - The `version` input matches `package.json` on `master`.
   - `CHANGELOG.md` has a `## [X.Y.Z]` entry.
   - The tag `vX.Y.Z` does not already exist on `origin`.
   - The Marketplace accepts this workflow for the `miguel-colmenares` publisher (the OIDC token exchange succeeds).
2. **Build matrix** (~10–15 min). Packages one `.vsix` per target (`darwin-x64`, `darwin-arm64`, `linux-x64`, `linux-arm64`, `win32-x64`, `win32-arm64`, `alpine-x64`, `alpine-arm64`) and runs `scripts/verify-vsix-activation.mjs` against each. The two `alpine-*` targets are built on the glibc Linux runners with `npm ci --libc=musl` and smoke-tested inside a `node:24-alpine` container.
3. **Tag and release** (~1 min). Re-verifies `master`'s `package.json` hasn't drifted, then creates the annotated tag `vX.Y.Z`, pushes it, and creates the GitHub Release with all eight `.vsix` files attached and auto-generated release notes.
4. **Publish** (~2 min). Uploads all eight `.vsix` files to the Marketplace via `vsce publish --oidc --packagePath dist/*.vsix`.
5. **Publish to Open VSX** (~2 min, `publish-openvsx` job). Starts after tag-and-release, in parallel with Publish, and calls [`publish-openvsx.yml`](../workflows/publish-openvsx.yml). It downloads the `.vsix` files of the release (eight since the Alpine targets, six for older releases; the workflow fails if it finds fewer than six) from the GitHub Release and runs `ovsx publish` once per file, skipping any target already on Open VSX.

If any step in preflight, build or tag-and-release fails, the workflow stops **before** the tag is created. The version number remains available and you can fix the issue and re-run.

If publish fails (e.g. Marketplace outage, policy removed mid-run), the tag and GitHub Release stay in place, and users can install manually from the release assets via `code --install-extension` while the maintainer investigates. To publish again, repair the cause and use **Re-run failed jobs** on the run (see [Emergency procedures](#emergency-procedures) below). There is no local publish: trusted publishing works only from GitHub Actions.

### Step 5 — Verify publication

1. Wait 5–10 minutes for the Marketplace CDN to update.
2. Confirm the new version is live: <https://marketplace.visualstudio.com/items?itemName=miguel-colmenares.css-js-minifier> and <https://open-vsx.org/extension/miguel-colmenares/css-js-minifier>.
3. Install and smoke-test:

   ```bash
   code --install-extension miguel-colmenares.css-js-minifier
   ```

4. If any GitHub issues were fixed in this release, close them referencing the release tag.

## Local safety nets (Husky hooks)

The repository ships with Husky-managed Git hooks that catch common mistakes locally, before they turn into CI failures or burned tag versions. See [`repository-rules.md`](../agent-docs/repository-rules.md#git-hooks-husky) for the full list, including the reasoning behind the "no `pre-tag`" design choice. The ones relevant to publishing:

- **`pre-push`** — refuses to push any `refs/tags/v*` from a local machine. Tags belong to the release workflow. If you need to release, dispatch `release.yml` instead.
- **`pre-commit`** — runs `npm run lint` on the whole `src/` tree, and if the commit changes `package.json` version, requires `CHANGELOG.md` to be staged in the same commit with a matching `## [X.Y.Z]` heading. This mirrors the workflow's preflight check exactly, so a bump commit that passes locally is guaranteed to pass in CI.
- **`commit-msg`** — enforces Conventional Commit format on the subject line.

## Troubleshooting

### Preflight fails on "Input version does not match package.json"

You dispatched the workflow with a version that doesn't match what's on `master`. Either you forgot to merge the bump PR, or you typed the wrong number. Confirm with `git show master:package.json | jq -r .version` and dispatch again with the matching value.

### Preflight fails on "CHANGELOG.md is missing an entry"

Open a follow-up PR that adds `## [X.Y.Z] - YYYY-MM-DD` at the top of `CHANGELOG.md`, merge, and re-dispatch.

### Preflight fails on "Tag vX.Y.Z already exists"

The tag was created by a previous run and cannot be reused (immutability policy). Bump `package.json` to the next available version on a new PR, merge, and dispatch with the new number.

### Preflight fails on the Marketplace policy check

The step is named "Verify the Marketplace trusted publishing policy accepts this workflow". The log says either that GitHub gave no OIDC token, or that the Marketplace refused the exchange with an HTTP status.

| Symptom | Cause | Fix |
| --- | --- | --- |
| `GitHub did not provide an OIDC token` | The job lost `id-token: write`. | Restore the permission on the `preflight` job. |
| The Marketplace refused the exchange (HTTP 401 or 403) | There is no policy, or it names another repository, owner or workflow file. `release.yml` was renamed. | Open the Trusted Publishing tab and fix or recreate the policy (see the prerequisites). |
| Any other HTTP status | A Marketplace outage or a change in its API. | Wait and re-dispatch. If it persists, read the response message in the log. |

**No tag was created**, so nothing is burned. Re-dispatch with the same version.

### Build matrix fails on a specific platform

Look at the failing job's log. Common causes:

- Native binding regression: `scripts/verify-vsix-activation.mjs` will report exactly which `require()` failed. Usually points at a missing entry in `optionalDependencies` or `.vscodeignore`.
- `alpine-x64` / `alpine-arm64` fail with `oxc-minify` unable to find its native binding: the musl binding was not installed. The `Install dependencies (musl bindings)` step must run `npm ci --libc=musl`. `--expect-libc musl` exiting `2` means the smoke test ran on a glibc host instead of the `node:24-alpine` container.
- Test flake: retry the job. If it fails twice, treat it as a real failure.

### Publish fails after tag was created

The tag and GitHub Release are in place; the Marketplace is missing the version. Recovery:

1. Investigate the failure (`vsce publish` output is in the job log). If it's a transient Marketplace error, wait and re-run the failed job (see [Emergency procedures](#emergency-procedures)).
2. If the policy was removed mid-run, recreate it (see the prerequisites), then re-run the failed job as described in [Emergency procedures](#emergency-procedures).
3. Do **not** try to re-cut the release under a different tag — the tag/release pair is immutable and users may already have installed from the GitHub assets.

### Publish to Open VSX fails

The tag, the GitHub Release and the Marketplace publish are unaffected, since the two registries do not depend on each other. The Open VSX publish also runs as its own workflow run, started by the release, so it cannot mark the release as failed: look for it under [Publish to Open VSX](https://github.com/miguelcolmenares/css-js-minifier/actions/workflows/publish-openvsx.yml), not inside the release run. The release job's summary links to it.

`ovsx` reports every target it could not publish and exits non-zero, so the log names the failures. Fix the cause and re-run, either the failed job or:

```bash
gh workflow run publish-openvsx.yml -f version=X.Y.Z
```

Targets already on Open VSX are skipped (`--skip-duplicate`), so it only uploads what is missing. The same dispatch publishes a version that was released before Open VSX support existed. Do not publish from a local machine.

Causes to check, in the order they are worth checking:

| Symptom in the log | Cause | Fix |
| --- | --- | --- |
| `No OIDC ID token available for trusted publishing` | The job lost `id-token: write`. | Restore the permission on the `publish` job in `publish-openvsx.yml`. |
| The token exchange is refused, and the log points at `/user-settings/trusted-publishers` | The OIDC claims do not match the registration. Almost always because the publish ran through `workflow_call` (the `workflow_ref` claim then names the caller) or `publish-openvsx.yml` was renamed. | Restore the `gh workflow run` dispatch in `release.yml` and the filename, or delete and recreate the registration for the new name. |
| `is not a verified owner of the namespace`, or the extension looks published but the API answers 404 | Namespace ownership lapsed. | `curl -s https://open-vsx.org/api/miguel-colmenares \| jq '.verified'` must return `true`. |
| Publishing is rejected over the publisher name | `publisher` in `package.json` no longer matches the namespace case for case. | It must stay exactly `miguel-colmenares`. |
| A timeout such as `No response from https://open-vsx.org/api/-/publish` | Registry outage or a slow upload. | Wait and dispatch again; nothing is duplicated. |

A token is never the cause any more: there is no `OVSX_PAT`. If one is ever added back as a repository secret **and** referenced in the job, `ovsx` prefers it and trusted publishing stops being used, silently.

## Emergency procedures

### Publish again after a failed publish step

Trusted publishing works only from GitHub Actions, so there is no local equivalent of the workflow's publish step. A global PAT no longer works since 2026-12-01.

1. First repair the cause: check the policy (see the prerequisites) and the job log.
2. Then use **Re-run failed jobs** on the failed `Build & Release` run in the Actions tab. The `publish` job asks GitHub for a new OIDC token on each attempt. This path has not been tested yet; if it does not work, say so here.
3. Check which targets the Marketplace already has before retrying. A version that already landed is refused as a duplicate, and this has not been tested with a partial upload.

If GitHub Actions itself is down, wait for it. A manual publish from a laptop would need a PAT, and no PAT route has been tried since the global ones were retired, so none is documented.

### Revoking trusted publishing

If the policy must be revoked, delete it in the Trusted Publishing tab of the publisher, then create it again with the values in the prerequisites. Nothing else needs rotating: there is no token and no repository secret.

### Unpublishing (extreme caution)

Unpublishing breaks every existing installation of the affected version. Use only for security-critical bugs.

```bash
# Unpublish a specific version.
npx @vscode/vsce unpublish miguel-colmenares.css-js-minifier@X.Y.Z

# Unpublish the entire extension (last resort).
npx @vscode/vsce unpublish miguel-colmenares.css-js-minifier
```

The tag and GitHub Release remain untouched by unpublishing — they must be dealt with separately if the intent is to fully erase a version, but the immutability ruleset blocks tag deletion.

## Reference

- [`.github/workflows/release.yml`](../workflows/release.yml) — the release workflow.
- [`.github/workflows/publish-openvsx.yml`](../workflows/publish-openvsx.yml) — the Open VSX publish, called by the release and dispatchable alone.
- [`AGENTS.md`](../../AGENTS.md) — the short agent entry file, with the hard rules for releases; [`release.md`](../agent-docs/release.md) and [`repository-rules.md`](../agent-docs/repository-rules.md) hold the release flow and the Husky hooks.
- [`CONTRIBUTING.md`](../../CONTRIBUTING.md) — contributor onboarding and CI matrix explanation.
- [VS Code Extension Publishing Guide](https://code.visualstudio.com/api/working-with-extensions/publishing-extension)
- [vsce CLI documentation](https://github.com/microsoft/vscode-vsce)
- [Trusted publishing in vsce](https://github.com/microsoft/vscode-vsce)
- [Marketplace Publisher Portal](https://marketplace.visualstudio.com/manage)
- [Open VSX: Publishing Extensions](https://github.com/eclipse/openvsx/wiki/Publishing-Extensions)
- [`ovsx` CLI](https://github.com/eclipse/openvsx/blob/master/cli/README.md)
- [Semantic Versioning](https://semver.org/)

---

**Last Updated**: 2026-07-22 (v1.3.3 introduced the workflow-driven release flow).
