# `Mintplex-Labs/anything-llm` — PR #7466 (Archived)

- **Repository:** [Mintplex-Labs/anything-llm](https://github.com/Mintplex-Labs/anything-llm)
- **Pull Request:** [#7466 — `feat(mcp): restrict MCP servers to specific workspaces (#7164)`](https://github.com/Mintplex-Labs/anything-llm/pull/7466)
- **Related Issue:** [#7164](https://github.com/Mintplex-Labs/anything-llm/issues/7164)
- **Status:** **Closed without merge** (December 7, 2026)
- **Maintainer Context:** Maintainer `@timothycarambat` closed the PR because the core team was already implementing per-workspace tools/MCP servers internally in `#6638` and was not taking external PRs on that critical path.
- **Diff Size:** `+467 / -13` across 9 full-stack files (Node.js server + React frontend)

---

## Implemented Design

- **Backward-Compatible Schema:** Added an optional `anythingllm.workspaces` allow-list to MCP server definitions in `anythingllm_mcp_servers.json`; servers without the field remained globally shared.
- **Fail-Closed Runtime Enforcement:** Updated `MCPCompatibilityLayer.convertServerToolsToPlugins()` (`server/utils/MCP/index.js`) and the hypervisor (`server/utils/MCP/hypervisor/index.js`) to enforce `isServerAllowedForWorkspace(name, workspaceSlug)` across both `agents/index.js` and `agents/ephemeral.js`.
- **Workspace Lifecycle Hygiene:** Updated `Workspace.delete()` (`server/models/workspace.js`) to strip deleted workspace slugs from restricted allow-lists so future workspaces reusing a slug cannot inherit stale access.
- **API & Admin UI:** Added workspace filtering to `GET /mcp-servers/list?workspaceSlug=...`, an admin-only `POST /mcp-servers/set-workspaces` endpoint, and per-workspace MCP server toggles in **Workspace Settings → Agent Configuration**.

## Verification

- Added unit/integration tests in `server/__tests__/utils/MCP/index.test.js`: `3/3` suites (`50/50` tests) passing.
- `server` ESLint passed with 0 errors across all modified server files.
