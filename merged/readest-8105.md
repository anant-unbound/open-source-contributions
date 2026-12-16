# `readest/readest` — PR #8105

- **Repository:** [readest/readest](https://github.com/readest/readest)
- **Pull Request:** [#8105 — `fix(library): preserve bookshelf scroll state across group navigation`](https://github.com/readest/readest/pull/8105)
- **Fixes:** [#8104](https://github.com/readest/readest/issues/8104) (authored)
- **Status:** **Merged** (November 30, 2026)
- **Diff Size:** `+307 / -143` across 6 files

---

## Problem

In libraries with hundreds of groups and tall multi-column grid rows (actual row height > Virtuoso's `defaultItemHeight={200}`), drilling into a group or nested subgroup and clicking **All** in the breadcrumb jumped the shelf to the wrong scroll position.

Previously, `page.tsx` saved/restored raw pixel `scrollTop` in `sessionStorage` during breadcrumb navigation, which drifted whenever actual row heights differed from `200px` or clamped upward before the `All` view expanded. Meanwhile, Virtuoso's `StateSnapshot` cache (`savedScrollStates`) only ran on component unmount/remount—not when `<BookshelfStream>` stayed mounted across group changes.

## Solution

- Moved group/breadcrumb scroll preservation from raw `scrollTop` in `page.tsx` (`saveScrollPosition` / `restoreScrollPosition`) into `BookshelfStream`'s Virtuoso `StateSnapshot` cache (`savedScrollStates`), keying the inner `VirtuosoShelf` on `scrollKey`.
- Normalized empty `group=` out of `scrollKey` in `Bookshelf.tsx` so returning to `All` (`?group=` → `""`) restores the exact `All` snapshot cleanly without flashing.
- Added a Chromium Playwright browser test verifying tall (`>200px`) 5-column grid rows return to the exact scroll offset and visible item after drilling into a subfolder and navigating back.

## Files Changed

- `apps/readest-app/src/app/library/components/Bookshelf.tsx`
- `apps/readest-app/src/app/library/components/BookshelfStream.tsx`
- `apps/readest-app/src/app/library/page.tsx`
- `apps/readest-app/src/app/library/utils/libraryUtils.ts`
- `apps/readest-app/src/__tests__/app/library/bookshelf-stream-keys.test.ts`
- `apps/readest-app/src/__tests__/bookshelves/stream.browser.test.tsx`

## Verification

- `pnpm --filter @readest/readest-app test:browser src/__tests__/bookshelves/`: `97/97` passed in Chromium.
- `pnpm --filter @readest/readest-app lint`, `pnpm format:check`, and `pnpm --filter @readest/readest-app build` passing.
