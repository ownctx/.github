# Security policy

This policy covers all repositories in the [`ownctx`](https://github.com/ownctx) GitHub organization:
`ownctx/cli`, `ownctx/templates`, `ownctx/catalog`, and `ownctx/.github`.

## Supported versions

Only the latest `1.x` release of `ownctx` receives security fixes.

## Report a vulnerability

Report security issues privately using GitHub's **Security → Report a vulnerability** tab on the affected repository.
If you are unsure which repository is affected, submit your report on
[`ownctx/cli`](https://github.com/ownctx/cli/security/advisories/new). Do not open a public issue or pull request.

Include the affected repository, your `ownctx` version (`npx ownctx --version`), the command you ran, and a minimal
reproduction. Expect an acknowledgment within 7 days and an initial assessment within 14 days.

## Scope

- Security reports cover the `ownctx` CLI (`ownctx/cli`), official templates in `ownctx/templates` (`@ownctx/*` and
  `gh:ownctx/*`), the `ownctx/catalog` index, and release pipelines (`.github/workflows/` and npm provenance).
- `ownctx` calls `npm`, `git`, and optionally `rulesync`; sends no telemetry; and never executes template scripts or
  hooks during `install`, `upgrade`, `templates`, `validate`, or `render`.
- Non-official templates show an interactive preview of scripts, hooks, and tool-config artifacts before writing (and
  require `--trust` alongside `--yes`).
- Report vulnerabilities in upstream tools (`rulesync`, Node.js, `git`, `npm`, or AI coding agents) to their
  respective maintainers.
