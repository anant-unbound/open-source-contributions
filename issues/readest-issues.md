# Bug Reports & Performance Investigations (`readest/readest`)

Detailed root-cause bug reports, reproduction steps, and feature proposals filed against [readest/readest](https://github.com/readest/readest).

---

## Issue #9642

- **Issue:** [readest/readest#9642 — Stale Reader window flushes full library array via `saveLibraryBooks` and clobbers Library edits (e.g., Mark as Finished)](https://github.com/readest/readest/issues/9642)
- **Status:** **Open** (Fix submitted in PR [#9649](../open/readest-9649.md); maintainer `@chrox` also opened [#9644](https://github.com/readest/readest/pull/9644))
- **Filed:** December 26, 2026

### Summary
Traced a desktop multi-webview persistence bug where marking an unopened book as **Finished** in the Library window rolled back to its previous state (`null`, month-old `readingStatusUpdatedAt`) upon closing Readest, even with cloud book sync and file-sync backends disabled. Confirmed via file modification timestamps and source inspection that an open Reader window's `flushPendingLibrarySave()` flushed its stale full-library `useLibraryStore` array through `saveLibraryBooks()`, unconditionally overwriting newer on-disk rows per hash. Submitted fix and regression tests in PR [#9649](../open/readest-9649.md).

---

## Issue #9643

- **Issue:** [readest/readest#9643 — FR: Update reading progress / location to the last page when marking a book as Finished](https://github.com/readest/readest/issues/9643)
- **Status:** **Open** (Awaiting maintainer triage)
- **Filed:** December 26, 2026

### Summary
Reported that `withReadingStatus` in `apps/readest-app/src/app/library/utils/libraryUtils.ts` updates `readingStatus: "finished"`, `readingStatusUpdatedAt`, and `updatedAt` without advancing `progress` (`[total, total]`) or `config.json` `location` CFI, causing books marked as Finished to reopen at page 1 or mid-book. Requested an option/behavior to update progress to 100% when marking a book finished.

---

## Issue #8223

- **Issue:** [readest/readest#8223 — Library loads full-resolution `cover.png` instead of cached thumbnails on startup](https://github.com/readest/readest/issues/8223)
- **Status:** **Closed (Fixed)** via merged PR [#8224](https://github.com/readest/readest/pull/8224)
- **Filed:** December 2, 2026

### Summary
Identified via WebView2 `asset.localhost` network inspection on a 1,500-book library (`~5.0 MB` `1400×2100` PNG covers) that `useLibraryStore.coverThumbnails` started empty on every desktop/mobile launch. Even with all 1,500 downscaled 512px JPEG thumbnails present in `cover-thumbnails/v1`, initial library render and fast scrolling triggered `24` (`115.49 MB`) and `216–222` (`~1.04–1.07 GB`) redundant full-res `cover.png` requests before swapping to cached thumbnails. Diagnosed the root cause and authored the fix in PR [#8224](../merged/readest-8224.md).

---

## Issue #8104

- **Issue:** [readest/readest#8104 — Returning to "All" via breadcrumb from a nested group jumps scroll position (Virtuoso regression of #3357)](https://github.com/readest/readest/issues/8104)
- **Status:** **Closed (Fixed)** via merged PR [#8105](https://github.com/readest/readest/pull/8105)
- **Filed:** November 29, 2026

### Summary
Reproduced and traced a scroll-restoration regression in a ~1,534-book / ~390-group library where navigating into nested groups and clicking **All** in the breadcrumb bar jumped several rows down or clamped near the top. Traced the bug to raw `scrollTop` restoration conflicting with `react-virtuoso`'s `defaultItemHeight={200}` on tall 5-column grid rows and `savedScrollStates` only firing on unmount. Authored the fix in PR [#8105](../merged/readest-8105.md).

---

## Issue #8230

- **Issue:** [readest/readest#8230 — `perf(library)`: cover pop-in on fast scroll and scroll-back remounts in large libraries](https://github.com/readest/readest/issues/8230)
- **Status:** **Closed (Not Planned)** (December 3, 2026)
- **Filed:** December 2, 2026

### Summary
Documented cover pop-in during fast reverse scrolling in large libraries caused by `<Virtuoso>` row unmounting (`overscan={400}`) combined with `loading='lazy'` on `<BookCover>`. Maintainer `@chrox` benchmarked the proposed eager-loading/overscan trade-offs against PR [#8233](https://github.com/readest/readest/pull/8233) across Linux CEF and Windows WebView2, finding that eager loading caused excessive memory usage (`+2–3 GB` when thumbnails aren't cached yet) in list-view groups.

---

## Issue #8122

- **Issue:** [readest/readest#8122 — FR: Keep book window open when clicking "Go to Library" with `openBookInNewWindow` enabled](https://github.com/readest/readest/issues/8122)
- **Status:** **Closed (Not Planned)** (December 2, 2026)
- **Filed:** November 29, 2026

### Summary
Proposed calling `ensureMainLibraryWindow(appService)` instead of `closeBooks(true)` when clicking **Go to Library** in a standalone desktop reader window while `openBookInNewWindow` is enabled. Maintainer `@chrox` clarified that Readest intentionally enforces closing the reader window back to the single main library window to avoid potential multi-window data conflicts.
