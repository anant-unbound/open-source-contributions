# `langfuse/langfuse` — PR #21671

- **Repository:** [langfuse/langfuse](https://github.com/langfuse/langfuse)
- **Pull Request:** [#21671 — `fix(shared): require backslash before low surrogate in greedy unicode escapes`](https://github.com/langfuse/langfuse/pull/21671)
- **Fixes:** [#21636](https://github.com/langfuse/langfuse/issues/21636)
- **Status:** **Open** (Submitted December 7, 2026; rebased onto `main` January 1, 2027 — `mergeable: true`, `Cursor Bugbot`, `ai-review-gate`, `CLA gate`, and `license/cla` passing)
- **Diff Size:** `+22 / -1` across 2 files

---

## Problem

In `decode()` (`packages/shared/src/utils/unicode.ts`, shared by `decodeUnicodeEscapesOnly` and `decodeUnicodeEscapesForJson`), the greedy surrogate-pair branch scanned past backslashes after a high surrogate (`let k = j + 5; while (...) k++`), which previously allowed `k === j + 5` (zero backslashes) to pair a lone high surrogate with literal text such as `\uD83DuDE00` and decode it as `😀`.

## Solution

- Added a `k > j + 5` guard so at least one backslash is required before the second `uXXXX` escape while preserving greedy handling of extra backslashes (e.g. `\uD83D\\uDE00` → `😀`).
- Kept lone high surrogates paired with literal non-escaped text intact as literal characters.

## Files Changed

- `packages/shared/src/utils/unicode.ts`
- `web/src/utils/unicode.unit.test.ts` (renamed from `unicode.clienttest.ts` on `main`)

## Verification

- `vitest` on `web/src/utils/unicode.unit.test.ts` (`16/16` passing) and `packages/shared/src/utils/stringify.unit.test.ts` (`11/11` passing), `oxfmt --check`, `oxlint --max-warnings 0`, `CLA gate`, `license/cla`, `Cursor Bugbot`, and `ai-review-gate` all passing on the rebased head (`6a09b085`).
