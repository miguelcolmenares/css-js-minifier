# Release flow (the important one)

Read this when you dispatch, change or diagnose a release, bump a version, or touch `release.yml` or `publish-openvsx.yml`. The hard rules are in [`AGENTS.md`](../../AGENTS.md). The maintainer runbook, [`publish-update-extension.instructions.md`](../instructions/publish-update-extension.instructions.md), is authoritative.

## End-to-end pipeline

```text
1. PR bumps package.json + CHANGELOG.md            (contributor / maintainer)
2. PR is squash-merged to master                   (maintainer)
3. gh workflow run release.yml -f version=X.Y.Z    (maintainer)
   ├─ preflight       — version match, changelog present, tag unused, Marketplace accepts this workflow (OIDC)
   ├─ build matrix    — 8 targets, .vsix per target, activation smoke test
   ├─ tag-and-release — annotated tag pushed, GitHub Release with .vsix assets
   ├─ publish         — vsce publish --oidc --packagePath dist/*.vsix     (VS Code Marketplace)
   └─ publish-openvsx — dispatches publish-openvsx.yml, which runs `ovsx publish --trusted-publishing` (Open VSX, OIDC)
```

`publish` and `publish-openvsx` both start after `tag-and-release` and are independent: a failure on one registry never blocks the other.

`publish-openvsx` is only a dispatcher. It runs `gh workflow run publish-openvsx.yml`, so the Open VSX publish happens in its own workflow run and cannot fail the release; the release job's summary links to it. The same command backfills or retries a version that already has a GitHub Release (`gh workflow run publish-openvsx.yml -f version=X.Y.Z`): it downloads the `.vsix` files from that release, and `--skip-duplicate` makes a target that is already on Open VSX a no-op.

**`publish-openvsx.yml` must stay a dispatch, not a `uses:` call.** It authenticates with Open VSX trusted publishing (OIDC) and no stored token. The trusted publisher registered at open-vsx.org names the file `publish-openvsx.yml`, and Open VSX matches the OIDC `workflow_ref` claim (it records `job_workflow_ref` without matching it). With `workflow_call` that claim names the *calling* workflow, so a reusable call would present `release.yml` and the token exchange would be refused. Renaming the file, or turning the dispatch back into `uses:`, breaks publishing until the registration is deleted and recreated.

## Why this design

Two invariants are enforced by external systems and drive every decision:

1. **Tag immutability.** The repository ruleset on `refs/tags/v*` blocks `deletion` and `non_fast_forward`. A pushed `v1.x.y` cannot be moved, deleted, or overwritten — ever.
2. **The Marketplace trusted publishing policy can change without a commit to blame.** If it is deleted, or stops naming this repository and `release.yml`, we must catch it **before** creating a tag on GitHub, otherwise the tag becomes an orphan (exists on GitHub, missing on Marketplace, and unfixable because of #1).

The preflight-first release workflow gives us: if the policy is broken, nothing gets created anywhere; if it is fine, the tag is created and immediately published, in one atomic-ish sequence.

**The Marketplace publish uses trusted publishing, with no stored token.** `vsce publish --oidc` gets a GitHub OIDC token for the audience `marketplace.visualstudio.com` and exchanges it for a credential that lives up to 15 minutes. It replaced the `VSCE_PAT` secret, because Microsoft retired global Azure DevOps PATs on 2026-12-01 (issue [#180](https://github.com/miguelcolmenares/css-js-minifier/issues/180)). `vsce verify-pat` has no OIDC mode, so the preflight does the token exchange itself and stops before any upload.

**`release.yml` must keep its file name.** The policy registered on the `miguel-colmenares` publisher (Trusted Publishing tab) names the repository `miguelcolmenares/css-js-minifier` and the workflow `release.yml`. Renaming the file, or moving the `publish` job into another workflow, breaks publishing until a new policy is created. Both `preflight` and `publish` need `id-token: write`.

## What to check before dispatching a release

- `package.json` on `master` has the intended version.
- `CHANGELOG.md` has a heading matching `^## \[X.Y.Z\]`.
- The tag `vX.Y.Z` does not already exist on `origin` (workflow will refuse otherwise).
- The Trusted Publishing tab of the `miguel-colmenares` publisher has a policy for `miguelcolmenares/css-js-minifier` and `release.yml`. No repository secret is needed.
- Open VSX needs **no secret**: the `miguel-colmenares` namespace is verified, the Eclipse Publisher Agreement is signed, and a trusted publisher for `publish-openvsx.yml` is registered, so the publish authenticates with OIDC. Nothing about it is checked in `preflight` because there is no credential to check; a failure there happens after the tag exists and is retried by dispatching `publish-openvsx.yml` again. To confirm the registry side at any time: `curl -s https://open-vsx.org/api/miguel-colmenares | jq '.verified'` returns `true`.

The workflow re-checks the first four in its `preflight` job (the policy through the OIDC token exchange), so you can't accidentally skip them.

## Cut a new release

Follow the release runbook in `publish-update-extension.instructions.md` (linked in the intro) — it is authoritative.

Short version:

```bash
# 1. Bump + changelog PR, get merged.
# 2. Dispatch release. The preflight checks the Marketplace policy.
gh workflow run release.yml -f version=X.Y.Z
```

## Release Flow (workflow-driven — do NOT push tags manually)

### Release Checklist

1. Bump `package.json` version (+ `src/extension.ts` `@version` header — see [Version Management](#version-management--documentation-standards) below).
2. Add `## [X.Y.Z] - YYYY-MM-DD` heading to `CHANGELOG.md`.
3. Commit both in the same commit. Convention: `chore: Release version X.Y.Z`.
4. Open PR → get the 8-target matrix green → squash-merge.
5. The Marketplace and Open VSX both publish with trusted publishing (OIDC), so there is no token or secret. The Marketplace policy is checked in preflight; Open VSX is not.
6. `gh workflow run release.yml -f version=X.Y.Z` and watch the run.

## Version Management & Documentation Standards

**CRITICAL Version Update Requirements:**

- **When changing version numbers:** Always update BOTH `package.json` AND `src/extension.ts`
- **In `src/extension.ts`:** Update the `@version` line in the file header TSDoc comment
- **For new functionality files:** Add `@since` comment ONLY in the file header TSDoc (not in individual functions)
- **Example version update:**

  ```typescript
  /**
   * @packageDocumentation
   * Main entry point for the CSS & JS Minifier VS Code extension.
   *
   * @author Miguel Colmenares
   * @version 1.3.0  // ← UPDATE THIS when version changes
   * @since 0.1.0
   */
  ```

**New File Documentation Standards:**

- **Header TSDoc:** Include `@since` with the version when the file was created
- **Function TSDoc:** Do NOT include `@since` in individual function documentation
- **Module exports:** Include comprehensive documentation with examples
