# Bug Reports & Performance Investigations (`readest/readest`)

Detailed root-cause bug reports, reproduction steps, and feature proposals filed against [readest/readest](https://github.com/readest/readest).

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
