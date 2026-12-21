# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project
adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.1] - 2026-11-30

### Maintenance
- Security: fixed 2 moderate advisories in the transitive `@modelcontextprotocol/sdk` -> `hono`/`@hono/node-server` chain via `npm audit fix` (`hono` 4.13.13 -> 4.13.23, `@hono/node-server` 2.1.4 -> 2.1.11): GHSA-qv5m-9pm6-hqp3, GHSA-jpvv-r467-5p4w, GHSA-4m76-xfj5-7975, GHSA-h7mg-cq63-vhpq, GHSA-3gg2-335m-rxc6, GHSA-46wx-v44x-9hh2, GHSA-4h7h-rv7c-7m2v. `npm audit` is now clean (0 vulnerabilities).
- Dependencies: bumped `@types/node` 26.6.6 -> 26.6.11 and `vitest` 5.1.1 -> 5.1.2 (in-range patch/minor).
- This absorbs Dependabot PR #1 (`hono` 4.13.13 -> 4.13.21) and PR #2 (`@hono/node-server` 2.1.4 -> 2.1.11), which auto-close.
- Security: fixed 1 critical advisory in the transitive `cross-spawn` dependency via `npm audit fix` (`cross-spawn` 7.0.6 -> 7.1.2): GHSA-ghv9-86vm-4v8m, GHSA-m6qr-m48x-3xhh, GHSA-w3gc-668g-rf8f. `npm audit` is now clean (0 vulnerabilities).
- `npm outdated` reported nothing else in range to bump; no open Dependabot PRs; GitHub Actions pins unchanged (already current).

### Maintenance — 2026-12-14
- Weekly dependency/security maintenance: bumped `@types/node` 26.6.11 -> 26.6.12 and `tsx` 4.23.13 -> 4.23.16 (in-range patch).
- `npm audit` (prod/moderate+ and full/high+) reported 0 vulnerabilities before and after; no fixes needed.
- No open Dependabot PRs; GitHub Actions pins unchanged (already current).
- No major-version bumps available in range; nothing left for a human on this pass.

### Maintenance — 2026-12-21
- Weekly dependency/security maintenance: bumped `@modelcontextprotocol/sdk` 1.32.2 -> 1.32.3 and `typescript` 7.0.2 -> 7.1.2 (in-range patch/minor via `npm update`).
- `npm audit` (prod/moderate+ and full/high+) reported 0 vulnerabilities before and after; no fixes needed.
- No open Dependabot PRs (open PR #3, `feat: add list_locks read tool`, is a human feature branch, not a dependency bump); GitHub Actions pins unchanged (already current).
- No major-version bumps available in range; nothing left for a human on this pass.

## [0.1.0] - 2026-11-23

### Added
- Initial release: a PostgreSQL MCP server on the suite's safe-by-default model.
- Read tools: `get_server_info`, `list_schemas`, `list_tables`, `describe_table`, `select_rows`, `run_query`,
  `explain_query`, `list_active_queries`, `get_database_stats`, `get_top_queries`, `list_roles`, `list_extensions`.
- Write tools: `insert_rows`, `update_rows`, `create_index`, `analyze_table`, `cancel_query`.
- Admin tools: `delete_rows`, `drop_table`, `terminate_backend` (need `POSTGRES_ALLOW_DELETE`), and `execute_sql`
  (only registered with `POSTGRES_ALLOW_RAW_SQL`).
- Reads run in a rolled-back `READ ONLY` transaction over the extended protocol; superuser connections are refused
  by default; schema allowlist / protected schemas; `POSTGRES_MAX_AFFECTED_ROWS` and `POSTGRES_MAX_ROWS` caps;
  secret-column and credential redaction.
- Human approvals bound to the exact tool + arguments and to the target's version (shared `elicit.ts` from
  `mcp-core` 0.2.x), `POSTGRES_REQUIRE_HUMAN_APPROVAL`, dry-run, JSON audit log, optional laya-guard.
