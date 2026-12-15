# Copilot instructions

The instructions for AI coding agents in this repository are in [`AGENTS.md`](../AGENTS.md). Read it first: it holds the project shape, the commands that run and the hard rules for releases, tags and branch protection.

Longer notes are in [`.github/agent-docs/`](agent-docs/), listed in the table of `AGENTS.md`. Path-scoped guidance is in [`.github/instructions/`](instructions/).

Hard rules for code review:

- Never turn the `publish-openvsx` dispatch into a reusable-workflow call, and never rename `publish-openvsx.yml` or `release.yml`: the trusted publishers are registered against those file names ([`release.md`](agent-docs/release.md)).
- Do not set `OVSX_PAT` in `publish-openvsx.yml`: a token takes precedence over trusted publishing and silently disables OIDC ([`release.md`](agent-docs/release.md)).
- Do not add a `push: tags: v*` trigger back to `release.yml`: tags must come from the preflight-gated dispatch ([`release.md`](agent-docs/release.md)).
- When a workflow that runs on `pull_request` is added, renamed or removed, update the `workflow_run.workflows` list in `auto-merge-dependabot.yml`, and never rename `Test on ubuntu-latest`, which would deadlock every PR ([`ci-and-automation.md`](agent-docs/ci-and-automation.md)).
