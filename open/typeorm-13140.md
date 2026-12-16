# `typeorm/typeorm` — PR #13140

- **Repository:** [typeorm/typeorm](https://github.com/typeorm/typeorm)
- **Pull Request:** [#13140 — `fix: support joined pagination on view entities without primary columns`](https://github.com/typeorm/typeorm/pull/13140)
- **Fixes:** [#11690](https://github.com/typeorm/typeorm/issues/11690)
- **Status:** **Open** (Submitted December 1, 2026)
- **Diff Size:** `+562 / -66` across 3 files

---

## Problem

`SelectQueryBuilder` previously relied solely on `metadata.primaryColumns` when constructing distinct pagination (`skip`/`take` with joins) and count queries (`getCount()`, `getManyAndCount()`). Because `@ViewEntity` classes often do not define a `@PrimaryColumn()`, `metadata.primaryColumns` was empty—producing invalid SQL (`SELECT DISTINCT FROM (...)`).

## Solution

- Added `getDistinctKeyColumns(metadata)` in `SelectQueryBuilder` to fall back to `metadata.columns` when `metadata.tableType === "view"` and `metadata.primaryColumns` is empty (matching `RawSqlResultsToEntityTransformer`).
- Updated `computeCountExpression()` and `executeEntitiesAndRawResults()` to use `keyColumns`, handling nullable view columns with `IS NULL` and throwing a clear `TypeORMError` when no selectable key columns exist.
- Added regression tests in `packages/typeorm/test/functional/view-entity/general/view-entity-general.test.ts`.

## Files Changed

- `packages/typeorm/src/query-builder/QueryExpressionMap.ts`
- `packages/typeorm/src/query-builder/SelectQueryBuilder.ts`
- `packages/typeorm/test/functional/view-entity/general/view-entity-general.test.ts`

## Verification

- Ran `tsc`, ESLint, Prettier, `view-entity-general.test.js`, and `query-builder/**/*.test.js` locally against `better-sqlite3` and `sqljs` (`454` passing).
