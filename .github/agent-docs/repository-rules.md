# Repository conventions

Read this when you commit, name a branch, open a pull request or change a Husky hook. The hard rules are in [`AGENTS.md`](../../AGENTS.md).

## Language

All technical content (code, comments, commits, PR titles, PR descriptions, issues, workflows, scripts, docs) is in **English**. User-facing UI strings live in the `l10n/` and `package.nls.*` bundles.

## Commit messages (Conventional Commits)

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

## Branch naming

- `feature/<description>` for new features
- `fix/<description>` for bug fixes
- `chore/<description>` for maintenance
- `docs/<description>` for documentation-only changes
- `refactor/<description>` for internal refactors

## PR conventions

- Title uses the same format as commit messages (`type: description`).
- Description includes what changed, why, and how to test.
- PRs that touch `src/**`, `package.json`, `package-lock.json`, `.vscodeignore`, `scripts/verify-vsix-activation.mjs`, `webpack.config.cjs`, or `.github/workflows/release.yml` automatically trigger the 8-target build matrix.
- Reviewer waits for all 8 matrix jobs to be green before merging. For PRs that do not touch the path-filtered files, the 8-target matrix will not run; proceed with merging once the four required status checks pass.

## Git hooks (Husky)

Installed via `npm ci` (the `prepare` script runs `husky`). Located in `.husky/`.

| Hook | Purpose | Bypass |
| --- | --- | --- |
| `pre-commit` | Runs `npm run lint` on the whole `src/` tree (~2–5 s), and — when `package.json` version is bumped in the staged diff — requires `CHANGELOG.md` to be staged in the same commit with a matching `## [X.Y.Z]` heading (same regex the release workflow uses) | `git commit --no-verify` |
| `commit-msg` | Enforces Conventional Commit format on the subject line | `git commit --no-verify` |
| `pre-push` | Refuses to push any `refs/tags/v*` (release tags must come from the workflow) | `git push --no-verify` — use only when explicitly recovering from an outage |

If you need to disable Husky entirely for a single command (e.g. inside a container that doesn't have Node), prepend `HUSKY=0` (use only in containers/CI):

```bash
HUSKY=0 git commit -m "chore: emergency commit"
```

### Why there is no `pre-tag` or `pre-release` hook

Git does not expose any hook that fires on `git tag`, and Husky can only wrap hooks that Git actually dispatches. The closest equivalents we use instead:

- **`pre-push` intercepts tag push.** A tag that only exists locally has no impact on the release pipeline, so blocking its creation is unnecessary; blocking the push is what matters. Our `pre-push` rejects any ref update whose remote name starts with `refs/tags/v`.
- **`pre-commit` intercepts the bump commit.** The moment before a release is committed (version bump + changelog) is our practical "pre-release" moment. Failing there keeps a mismatched bump/changelog from ever landing on master, which in turn keeps the release workflow's preflight from ever needing to reject it.

There is a Git hook called `reference-transaction` (introduced in Git 2.28) that can intercept local tag creation. We deliberately do not use it: it would also block `git tag` for local experimentation, and it adds no protection over `pre-push` because an un-pushed tag cannot burn a version.

### Add / modify a Husky hook

1. Create or edit the script in `.husky/<hook-name>`.
2. `chmod +x .husky/<hook-name>`.
3. Test locally with a fake commit / push scenario before pushing.
4. Update the "Git hooks" table in this file.

## GitHub CLI examples

The pager rule is in [`AGENTS.md`](../../AGENTS.md).

- **Examples**:
  - `PAGER=cat gh pr list` or `gh pr list | cat`
  - `PAGER=cat gh run view <id>` or `gh run view <id> | cat`
  - `PAGER=cat gh workflow list` or `gh workflow list | cat`
- **Reason**: Prevents pager issues and ensures complete output in terminal tools
