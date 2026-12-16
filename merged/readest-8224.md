# `readest/readest` — PR #8224

- **Repository:** [readest/readest](https://github.com/readest/readest)
- **Pull Request:** [#8224 — `perf(library): hydrate cached cover thumbnails on startup`](https://github.com/readest/readest/pull/8224)
- **Fixes:** [#8223](https://github.com/readest/readest/issues/8223) (authored)
- **Status:** **Merged** (December 2, 2026)
- **Diff Size:** `+157 / -2` across 5 files

---

## Problem

Even when `cover-thumbnails/v1` already held downscaled 512px JPEG thumbnails on disk, `useLibraryStore.coverThumbnails` started empty on every desktop/mobile app launch. `NativeAppService` only populated the thumbnail map reactively via `cover-thumbnail-ready` events after `<BookCover>` intersected the viewport.

As a result, every visible book card on startup and during fast scrolling first requested and decoded its full-resolution `cover.png` (often `~3–18 MB`, `1400×2100`) before later swapping to the cached thumbnail.

## Solution

- Hydrated matching cached thumbnails from `cover-thumbnails/v1` during `NativeAppService.loadLibraryBooks()` before the library grid renders (strictly matching valid `<32-hex-bookHash>-<32-hex-coverHash|legacy>.jpg` filenames and ignoring empty/corrupt 0-byte files so they get rebuilt).
- Added batched `setBookCoverThumbnails` in `src/store/libraryStore.ts` to populate cached entries in a single store update without overwriting newer entries or touching `library.json`.
- Left `BookCoverViewer`, missing-cover fallbacks, and the Web build (`supportsCoverThumbnailOptimization = false`) unaffected.
- Collaborated with maintainer `@chrox`, who refined the final commits to reuse the existing `read_dir` capability instead of adding a new Tauri Rust command and to skip 0-byte interrupted thumbnail writes.

## Benchmarks (1,500-Book Library, Windows WebView2 Release Build)

Medians across 3 runs each on `upstream/main` (`4ab251d45`) vs. PR branch with WebView2 HTTP caches cleared before every run (~5.0 MB `1400×2100` PNG covers, all 1,500 thumbnails cached):

| Metric | Before | After | Delta |
| --- | ---: | ---: | --- |
| First visible covers | `1493.8 ms` | **`896.5 ms`** | **-40.0%** |
| Thumbnails settled | `1815.6 ms` | **`901.0 ms`** | **-50.4%** |
| Open `cover.png` requests | `24` (`115.49 MB`) | **`0` (`0 MB`)** | **Eliminated** |
| Fast scroll (`8 × 1200px`) | `5170.0 ms` | **`596.0 ms`** | **8.7× faster** |
| Total `cover.png` requests (open + scroll) | `222` (`1069.97 MB`) | **`0` (`0 MB`)** | **-1.07 GB I/O** |
| Startup hydration overhead | — | **`13.6 ms`** | Total overhead |

Maintainer `@chrox` also verified on Linux CEF release builds (50–1,500 books) and Windows 11 WebView2 (50 books), confirming `0` `cover.png` requests and ~`0.8 s` thumbnail settle time on Linux (down from ~`2.5 s`).

## Files Changed

- `apps/readest-app/src/services/nativeAppService.ts`
- `apps/readest-app/src/services/coverThumbnailService.ts`
- `apps/readest-app/src/store/libraryStore.ts`
- `apps/readest-app/src/__tests__/services/native-app-service-window.test.ts`
- `apps/readest-app/src/__tests__/store/library-store.test.ts`
