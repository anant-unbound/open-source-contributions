# Open Source Contributions — Anant Kaurav

[![GitHub Profile](https://img.shields.io/badge/GitHub-@anant--unbound-181717?style=flat&logo=github)](https://github.com/anant-unbound)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Anant%20Kaurav-0A66C2?style=flat&logo=linkedin)](https://www.linkedin.com/in/anant-kaurav-83a6b1361/)

A curated, factual log of my external open-source contributions—pull requests, performance benchmarks, bug investigations, and archived patches—maintained as a single reference link for my resume.

> **Transparency Note:** Every entry below links directly to the upstream pull request or issue and accurately distinguishes between **Merged**, **Open (Under Review)**, and **Closed / Superseded** work.

---

## Snapshot

| Category | Count | Repositories |
| --- | ---: | --- |
| **Merged Pull Requests** | **4** | `octokit/octokit.js` (1, released in `v5.0.6`), `readest/readest` (3) |
| **Open Pull Requests (Under Review)** | **4** | `readest/readest` (1), `typeorm/typeorm` (1), `taskforcesh/bullmq` (1), `langfuse/langfuse` (1) |
| **Bug Reports & Performance Diagnostics** | **7** | `readest/readest` (`#8223`, `#8104`, `#9642` resolved; `#10210`, `#9643` open; `#8230`, `#8122` closed with findings) |
| **Archived / Superseded Patches** | **7** | `microsoft/PowerToys` (1), `Mintplex-Labs/anything-llm` (1), `readest/readest` (5) |

**Core Technologies:** TypeScript, React, Next.js, Node.js, C#, SQL / Query Builders, Redis / BullMQ, Playwright, Vitest

---

## 1. Merged Pull Requests

| Repository | PR | Title | Highlight & Impact | Stack | Details |
| --- | --- | --- | --- | --- | --- |
| [`octokit/octokit.js`](https://github.com/octokit/octokit.js) | [#2984](https://github.com/octokit/octokit.js/pull/2984) | `fix(app): support OAuthApp in createNodeMiddleware` | Added TypeScript overloads and runtime delegation to `@octokit/oauth-app` for `OAuthApp` instances; **shipped in `octokit@5.0.6`** | TypeScript, Node.js | [Read breakdown](./merged/octokit-js-2984.md) |
| [`readest/readest`](https://github.com/readest/readest) | [#8224](https://github.com/readest/readest/pull/8224) | `perf(library): hydrate cached cover thumbnails on startup` | Eliminated `115 MB`–`1.07 GB` of redundant full-res `cover.png` loads on startup/scroll; **40% faster** first covers & **8.7× faster** scroll on 1,500-book library | TypeScript, React, Tauri | [Read breakdown](./merged/readest-8224.md) |
| [`readest/readest`](https://github.com/readest/readest) | [#8162](https://github.com/readest/readest/pull/8162) | `fix(pdf): pass empty object instead of undefined when clearing pageColors` | Fixed `foliate-js` `TypeError` crash when toggling theme colors off on paginated PDFs; added Vitest + Playwright tests | TypeScript, React, Playwright | [Read breakdown](./merged/readest-8162.md) |
| [`readest/readest`](https://github.com/readest/readest/pull/8105) | [#8105](https://github.com/readest/readest/pull/8105) | `fix(library): preserve bookshelf scroll state across group navigation` | Replaced drifting `scrollTop` restoration with Virtuoso `StateSnapshot` caching keyed by normalized `scrollKey` | TypeScript, React, Virtuoso | [Read breakdown](./merged/readest-8105.md) |

---

## 2. Open Pull Requests (Under Review)

| Repository | PR | Title | Scope & Verification | Stack | Details |
| --- | --- | --- | --- | --- | --- |
| [`readest/readest`](https://github.com/readest/readest) | [#10211](https://github.com/readest/readest/pull/10211) | `fix(windows): avoid shadowing thumbnail handlers for non-Readest defaults (#10210)` | Fixes `#10210` (`+540/-49`, `4` files); checks `IExtractImage` (`{BB2E617C-...}`), `SystemFileAssociations`, and active ProgID/`UserChoiceLatest` before claiming `.<ext>`, cleans stale slots with rollback, and registers `Readest.<ext>` ProgIDs (`8/8` `windows_thumbnail` + `13/13` `src-tauri` `windows::` tests, `PR gate` & `CI gate` passed) | Rust, NSIS, Windows Shell | [Read breakdown](./open/readest-10211.md) |
| [`typeorm/typeorm`](https://github.com/typeorm/typeorm) | [#13140](https://github.com/typeorm/typeorm/pull/13140) | `fix: support joined pagination on view entities without primary columns` | Fixes `#11690` in `SelectQueryBuilder` (`+936/-78`); unifies grouped view pagination, derived `SELECT DISTINCT` counts & collision-free fallback (`476` tests passing on `better-sqlite3` & `sqljs`) | TypeScript, SQL | [Read breakdown](./open/typeorm-13140.md) |
| [`taskforcesh/bullmq`](https://github.com/taskforcesh/bullmq) | [#5256](https://github.com/taskforcesh/bullmq/pull/5256) | `fix(flow-producer): propagate child errors in add and map addBulk ids per entry` | Addresses `#5147` (`+328/-16`); tracks `FlowJobEntry` → `Job` via `WeakMap`, propagates child errors in `add()` (preserving `-7`), fixes `addBulk()` ID mapping + cross-SDK port audit (`7/7` unit tests) | TypeScript, Redis | [Read breakdown](./open/bullmq-5256.md) |
| [`langfuse/langfuse`](https://github.com/langfuse/langfuse) | [#21671](https://github.com/langfuse/langfuse/pull/21671) | `fix(shared): require backslash before low surrogate in greedy unicode escapes` | Fixes `#21636` in shared `decode()` (`decodeUnicodeEscapesOnly` & `decodeUnicodeEscapesForJson`); prevents `\uD83DuDE00` → `😀` (`Cursor Bugbot` & `ai-review-gate` passed) | TypeScript | [Read breakdown](./open/langfuse-21671.md) |

---

## 3. Bug Reports & Performance Investigations

| Repository | Issue | Title | Outcome | Details |
| --- | --- | --- | --- | --- |
| [`readest/readest`](https://github.com/readest/readest) | [#10210](https://github.com/readest/readest/issues/10210) | `[Windows] Enabling Explorer thumbnails shadows IExtractImage/ProgID handlers and breaks .cbz/.cbr/.pdf thumbnails when Readest is not the default app` | **Open** — fix submitted in PR [#10211](https://github.com/readest/readest/pull/10211) | [Read notes](./issues/readest-issues.md#issue-10210) |
| [`readest/readest`](https://github.com/readest/readest) | [#9642](https://github.com/readest/readest/issues/9642) | Stale Reader window flushes full library array via `saveLibraryBooks` and clobbers Library edits | **Closed (Fixed)** via merged PR [#9644](https://github.com/readest/readest/pull/9644) (`f2c43c6fa9`, crediting bug report & 2 edge cases from PR [#9649](https://github.com/readest/readest/pull/9649)) | [Read notes](./issues/readest-issues.md#issue-9642) |
| [`readest/readest`](https://github.com/readest/readest) | [#9643](https://github.com/readest/readest/issues/9643) | FR: Update reading progress / location to the last page when marking a book as Finished | **Open** — noted as a feature request by `@chrox` | [Read notes](./issues/readest-issues.md#issue-9643) |
| [`readest/readest`](https://github.com/readest/readest) | [#8223](https://github.com/readest/readest/issues/8223) | Library loads full-resolution `cover.png` instead of cached thumbnails on startup | **Resolved & closed** via merged PR [#8224](https://github.com/readest/readest/pull/8224) | [Read notes](./issues/readest-issues.md#issue-8223) |
| [`readest/readest`](https://github.com/readest/readest/issues/8104) | [#8104](https://github.com/readest/readest/issues/8104) | Returning to "All" via breadcrumb from a nested group jumps scroll position | **Resolved & closed** via merged PR [#8105](https://github.com/readest/readest/pull/8105) | [Read notes](./issues/readest-issues.md#issue-8104) |
| [`readest/readest`](https://github.com/readest/readest) | [#8230](https://github.com/readest/readest/issues/8230) | Cover pop-in on fast scroll and scroll-back remounts in large libraries | Closed as not planned after maintainer benchmarked memory trade-offs across CEF & WebView2 | [Read notes](./issues/readest-issues.md#issue-8230) |
| [`readest/readest`](https://github.com/readest/readest/issues/8122) | [#8122](https://github.com/readest/readest/issues/8122) | Keep book window open when clicking "Go to Library" with `openBookInNewWindow` | Closed as not planned (single library window design to avoid data conflicts) | [Read notes](./issues/readest-issues.md#issue-8122) |

---

## 4. Archived / Superseded Engineering Patches

These pull requests represent substantial implementation and testing work that was closed without merging—typically because maintainers had an internal refactor in flight, landed an alternative design, or already had an earlier PR open. They are documented separately here for technical context.

| Repository | PR | Title | Diff | Reason Closed | Details |
| --- | --- | --- | --- | --- | --- |
| [`microsoft/PowerToys`](https://github.com/microsoft/PowerToys) | [#52695](https://github.com/microsoft/PowerToys/pull/52695) | Fix CmdPal Win32 shortcut deduplication and watcher sync | `+495 / -109` (4 files, 92/92 unit tests) | Core team already had a set of CmdPal Apps refactor PRs open | [Read breakdown](./archive/powertoys-52695.md) |
| [`Mintplex-Labs/anything-llm`](https://github.com/Mintplex-Labs/anything-llm) | [#7466](https://github.com/Mintplex-Labs/anything-llm/pull/7466) | `feat(mcp): restrict MCP servers to specific workspaces (#7164)` | `+467 / -13` (9 files, 50/50 tests) | Core team was already implementing per-workspace tools internally (`#6638`) | [Read breakdown](./archive/anything-llm-7466.md) |
| [`readest/readest`](https://github.com/readest/readest) | [#9649](https://github.com/readest/readest/pull/9649) | `fix(library): prevent stale reader saves from clobbering library edits` | `+237 / -4` (4 files, 96/96 test files) | Superseded by maintainer PR [#9644](https://github.com/readest/readest/pull/9644), which adopted `#9649`'s backup & unread-book fixes with commit credit (`f2c43c6fa9`) | [Read breakdown](./archive/readest-closed-prs.md#pr-9649) |
| [`readest/readest`](https://github.com/readest/readest) | [#8231](https://github.com/readest/readest/pull/8231) | `perf(library): eager-load virtualized shelf covers and tune overscan` | `+462 / -23` (12 files) | Maintainer landed `#8233` first and measured high list-view memory overhead | [Read breakdown](./archive/readest-closed-prs.md#pr-8231) |
| [`readest/readest`](https://github.com/readest/readest) | [#8177](https://github.com/readest/readest/pull/8177) | `fix(reader): isolate chrome overlays so scrolled scrollbar keeps drag focus` | `+239 / -4` (5 files) | Maintainer traced remaining edge case to Auto Scroll's page-wipe host (`#8215`) | [Read breakdown](./archive/readest-closed-prs.md#pr-8177) |
| [`readest/readest`](https://github.com/readest/readest) | [#8161](https://github.com/readest/readest/pull/8161) | `fix(reader): handle center toolbar zone on clicks outside page iframe` | `+86 / -49` (2 files, 57/57 tests) | Closed without merge | [Read breakdown](./archive/readest-closed-prs.md#pr-8161) |
| [`readest/readest`](https://github.com/readest/readest) | [#8160](https://github.com/readest/readest/pull/8160) | `fix(tts): suspend mini player auto-hide while pointer is over it (#8142)` | `+69 / -3` (5 files, 51/51 tests) | Duplicate of an existing open PR (`#8145`) | [Read breakdown](./archive/readest-closed-prs.md#pr-8160) |

---

## Repository Structure

```text
.
├── README.md
├── merged/
│   ├── octokit-js-2984.md
│   ├── readest-8224.md
│   ├── readest-8162.md
│   └── readest-8105.md
├── open/
│   ├── readest-10211.md
│   ├── typeorm-13140.md
│   ├── bullmq-5256.md
│   └── langfuse-21671.md
├── issues/
│   └── readest-issues.md
└── archive/
    ├── powertoys-52695.md
    ├── anything-llm-7466.md
    └── readest-closed-prs.md
```
