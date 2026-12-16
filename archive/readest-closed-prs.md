# Closed / Superseded `readest/readest` Pull Requests (Archive)

These pull requests were closed without merging because maintainers landed a different root-cause fix, measured unfavorable cross-platform trade-offs, or already had an earlier PR open.

---

## PR #8231

- **Pull Request:** [#8231 — `perf(library): eager-load virtualized shelf covers and tune overscan`](https://github.com/readest/readest/pull/8231)
- **Related Issue:** [#8230](https://github.com/readest/readest/issues/8230)
- **Status:** **Closed** (December 3, 2026) · **Diff:** `+462 / -23` across 12 files
- **Summary:** Introduced `EagerBookCoversContext` so virtualized `BookshelfStream` rows used `loading='eager'` + `decoding='async'` with `overscan={800}`, while keeping `loading='lazy'` on non-virtualized grids.
- **Reason Closed & Takeaway:** Maintainer `@chrox` benchmarked the branch after landing `#8233` (first-render cached thumbnails) and found that eager loading forced list-view horizontal groups (e.g., 300-book groups) to load every cover at once, spiking memory to `5.5–6.1 GB` when thumbnails weren't cached yet (the exact WebKit GPU crash `#3842` prevented on iOS). Reinforced measuring memory impact across all views and tight-memory mobile targets before proposing DOM/image preloading changes.

---

## PR #8177

- **Pull Request:** [#8177 — `fix(reader): isolate chrome overlays so scrolled scrollbar keeps drag focus`](https://github.com/readest/readest/pull/8177)
- **Related Issue:** [#7796](https://github.com/readest/readest/issues/7796)
- **Status:** **Closed** (December 2, 2026) · **Diff:** `+239 / -4` across 5 files
- **Summary:** Promoted `HeaderBar`, `FooterBar`, `.sectioninfo`, and `.progressinfo` overlays to GPU compositor layers (`transform-gpu`) and added a browser test for Fluent overlay scrollbar drag stability in Windows WebView2.
- **Reason Closed & Takeaway:** Maintainer `@chrox` tested the branch on WebView2 `158.0.4370.45` and traced the remaining drag-loss edge case to a third empty layer—Auto Scroll's page-wipe host added in `#7869`—which was fixed directly in `#8215`.

---

## PR #8161

- **Pull Request:** [#8161 — `fix(reader): handle center toolbar zone on clicks outside page iframe`](https://github.com/readest/readest/pull/8161)
- **Related Issue:** [#8116](https://github.com/readest/readest/issues/8116)
- **Status:** **Closed** (December 1, 2026) · **Diff:** `+86 / -49` across 2 files
- **Summary:** Extracted shared `handleClickZone` logic in `usePagination.ts` so container clicks outside `<foliate-view>` iframes (e.g., below short sections in Single Section Scroll) respected the center 25% toolbar-toggle zone and page-turn options; verified with `57/57` unit tests across 6 `usePagination-*` suites.

---

## PR #8160

- **Pull Request:** [#8160 — `fix(tts): suspend mini player auto-hide while pointer is over it (#8142)`](https://github.com/readest/readest/pull/8160)
- **Related Issue:** [#8142](https://github.com/readest/readest/issues/8142)
- **Status:** **Closed** (December 1, 2026) · **Diff:** `+69 / -3` across 5 files
- **Summary:** Tracked `onMouseEnter` / `onMouseLeave` on `TTSMiniPlayer` to pause the 5-second auto-hide timer while hovered (`51/51` unit tests passing).
- **Reason Closed:** Closed by `@chrox` as a duplicate of an earlier open PR (`#8145`).
