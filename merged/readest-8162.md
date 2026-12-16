# `readest/readest` — PR #8162

- **Repository:** [readest/readest](https://github.com/readest/readest)
- **Pull Request:** [#8162 — `fix(pdf): pass empty object instead of undefined when clearing pageColors`](https://github.com/readest/readest/pull/8162)
- **Fixes:** [#8137](https://github.com/readest/readest/issues/8137)
- **Status:** **Merged** (December 1, 2026)
- **Diff Size:** `+218 / -5` across 4 files

---

## Problem

Toggling **Apply Theme Colors** off while reading a PDF caused `getPDFPageColors(...)` to return `undefined`. Assigning `undefined` to `renderer.pageColors` caused `foliate-js` (`fixed-layout.js`) to throw `TypeError: Cannot read properties of undefined (reading 'background')` inside `#render()`.

## Solution

- Updated `FoliateViewer.tsx` to assign `{}` instead of `undefined` when clearing `renderer.pageColors` (matching the renderer's own initial default `{}`).
- Updated `pageColors` property types in `src/types/view.ts` to be optional.
- Collaborated with maintainer `@chrox`, who added a paginated renderer case to the Playwright browser test (`fixed-layout-page-colors.browser.test.ts`) to cover the exact failing path.

## Files Changed

- `apps/readest-app/src/app/reader/components/FoliateViewer.tsx`
- `apps/readest-app/src/types/view.ts`
- `apps/readest-app/src/__tests__/app/reader/foliate-viewer-pdf-page-colors.test.tsx`
- `apps/readest-app/src/__tests__/document/fixed-layout-page-colors.browser.test.ts`

## Verification

- Unit tests (`foliate-viewer-pdf-page-colors.test.tsx` and reader suite): `1,168` tests passing.
- Playwright browser test (`fixed-layout-page-colors.browser.test.ts`) passing in Chromium on both scrolled and paginated renderers.
- `tsc --noEmit`, `pnpm lint`, and `pnpm format:check` passing.
