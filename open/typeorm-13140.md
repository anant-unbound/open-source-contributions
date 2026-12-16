# `typeorm/typeorm` — PR #13140

- **Repository:** [typeorm/typeorm](https://github.com/typeorm/typeorm)
- **Pull Request:** [#13140 — `fix: support joined pagination on view entities without primary columns`](https://github.com/typeorm/typeorm/pull/13140)
- **Fixes:** [#11690](https://github.com/typeorm/typeorm/issues/11690)
- **Status:** **Open** (Submitted December 1, 2026; updated December 16, 2026)
- **Diff Size:** `+936 / -78` across 3 files

---

## Problem

`SelectQueryBuilder` previously relied solely on `metadata.primaryColumns` when constructing distinct pagination (`skip`/`take` with joins) and count queries (`getCount()`, `getManyAndCount()`). Because `@ViewEntity` classes often do not define a `@PrimaryColumn()`, `metadata.primaryColumns` was empty—producing invalid SQL (`SELECT DISTINCT FROM (...)`).

## Solution

- Added `getDistinctKeyColumns(metadata)` and `getJoinedPaginationKeyColumns()` in `SelectQueryBuilder` to fall back to comparable physical view columns when `metadata.tableType === "view"` and `metadata.primaryColumns` is empty, while paging coarsely grouped queries directly with `offset`/`limit`.
- Updated `executeCountQuery()` to count joined primary-keyless views via a derived `SELECT DISTINCT` subquery over native column values (with collision-free `~t`/`~p` delimiter escaping and MSSQL `datetime` `CONVERT(..., 121/127)` precision preservation in `computeDistinctCountExpression()`).
- Added regression tests in `packages/typeorm/test/functional/view-entity/general/view-entity-general.test.ts`.

## Files Changed

- `packages/typeorm/src/query-builder/QueryExpressionMap.ts`
- `packages/typeorm/src/query-builder/SelectQueryBuilder.ts`
- `packages/typeorm/test/functional/view-entity/general/view-entity-general.test.ts`

## Verification

- Ran `tsc --noEmit`, `compile`, ESLint, Prettier, `view-entity/**/*.test.js`, and `query-builder/**/*.test.js` locally against `better-sqlite3` and `sqljs` (`476` passing, `7` pending).
