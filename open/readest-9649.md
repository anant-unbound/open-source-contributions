# `readest/readest` — PR #9649

- **Repository:** [readest/readest](https://github.com/readest/readest)
- **Pull Request:** [#9649 — `fix(library): prevent stale reader saves from clobbering library edits`](https://github.com/readest/readest/pull/9649)
- **Fixes:** [#9642](https://github.com/readest/readest/issues/9642)
- **Status:** **Open** (Submitted December 26, 2026) · All PR checks & CodeRabbit passing (`CLEAN` / `MERGEABLE`)
- **Diff Size:** `+237 / -4` across 4 files

---

## Problem

On desktop (multi-webview Tauri), each Reader window keeps its own `useLibraryStore` snapshot loaded when the window opened. When another book was edited in the Library window (e.g., marked as **Finished**) while a Reader window was open, the Reader window's `scheduleLibrarySave` / `flushPendingLibrarySave` flushed its entire stale `library` array through `saveLibraryBooks()`, which unconditionally overwrote every matching hash on disk—reverting unrelated books' `readingStatus` and field edits.

## Solution

- Scoped `saveLibraryAfterReading` in `bookDataStore.ts` to submit only the book hashes actually modified by `saveConfig` since the last save (`hashes.has(book.hash)`), passing `throwOnFailure: true` and restoring failed hashes to `readSinceLibrarySave` with a rescheduled retry if persistence fails.
- Updated `saveLibraryBooks` in `libraryService.ts` to skip existing on-disk rows outside `options.reading.hashes` during a reading save, and added `preserveFresherOnDiskFields()` (scoped to `options.reading` so authoritative non-reading saves like backup restores are unaffected) to retain strictly newer on-disk `readingStatusUpdatedAt`, `metadataUpdatedAt`, `coverUpdatedAt`, and `groupUpdatedAt` fields.
- Added regression tests covering cross-window stale-array skipping, same-book fresher field-clock preservation, non-reading backup cover replacement, and failed-save hash recovery/retry.

## Files Changed

- `apps/readest-app/src/services/libraryService.ts`
- `apps/readest-app/src/store/bookDataStore.ts`
- `apps/readest-app/src/__tests__/services/suites/library-tests.ts`
- `apps/readest-app/src/__tests__/store/book-data-store.test.ts`

## Verification

- Locally: `pnpm format:check` (`4,057` files) and `pnpm lint` (`tsc --noEmit && biome lint .`, `3,934` files, `0` errors) passing; targeted Vitest suite across `app/library`, `*app-service*`, `book-data-store`, `library-store`, and `reader-content-close-*` (`96/96` files, `929/929` tests passing with Node 26 `--localstorage-file`).
- Upstream CI: All checks passing (`PR gate`, `CI gate`, `CodeQL`, `build_web_app`, `test_web_app (1)` & `(2)`, `test_web_browser`, `test_extensions`, `build_tauri_app`, `rust_lint`, `koplugin_rust_lint`, `nix_flake_check`, and `CodeRabbit`).
