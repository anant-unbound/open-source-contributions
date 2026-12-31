# `readest/readest` — PR #10211

- **Repository:** [readest/readest](https://github.com/readest/readest)
- **Pull Request:** [#10211 — `fix(windows): avoid shadowing thumbnail handlers for non-Readest defaults (#10210)`](https://github.com/readest/readest/pull/10211)
- **Fixes:** [#10210](https://github.com/readest/readest/issues/10210)
- **Status:** **Open** (Submitted December 31, 2026) · `PR gate`, `CI gate`, and `CodeQL gate` passed; full CI running
- **Diff Size:** `+594 / -63` across 5 files

---

## Problem

Enabling **Use Readest for File Explorer thumbnails** on Windows wrote Readest's `IThumbnailProvider` CLSID (`{A1B2C3D4-E5F6-7890-ABCD-EF1234567890}`) under `HKCU\Software\Classes\.<ext>\ShellEx\{e357fccd-a995-4576-b01f-234630154e96}` for all 9 supported extensions whenever that slot was empty. This ignored `IExtractImage` handlers (`{BB2E617C-0920-11d1-9A0B-00C04FC2D6C1}`, e.g., CBX Shell), `SystemFileAssociations`, and active ProgID handlers, while `com_provider.rs` returned `E_FAIL` (`0x8004B200`) whenever Readest was not the default app for that extension (e.g., OpenComic/SumatraPDF for `.cbz` or Edge for `.pdf`).

## Solution

- Checked both `IThumbnailProvider` (`{e357fccd-...}`) and `IExtractImage` (`{BB2E617C-...}`) across `.<ext>`, `SystemFileAssociations\.<ext>`, and the active ProgID (`UserChoiceLatest\ProgId` → `UserChoice\ProgId` → `.<ext>` default) in `explorer_thumbnails.rs`, `installer-hooks.nsh`, and `com_provider.rs` (`register_server_impl`).
- Claimed `.<ext>\ShellEx\{e357fccd-...}` only when no competing handler exists and the active ProgID resolves to Readest, cleaning up stale per-user Readest slots on ineligible extensions (with rollback on error in `explorer_thumbnails.rs`).
- Registered `ShellEx\{e357fccd-...}` on `Readest.txt`, `Readest.pdf`, and `Readest.cbz` (skipping unsupported `Readest.md`, while still cleaning any stale slot) when opted in (and removed it on disable/uninstall) so **Open with → Always** enables thumbnails without touching other apps' defaults.
- Resolved the active ProgID via `AssocQueryStringW(ASSOCSTR_PROGID)` in `com_provider.rs`, ordered `REGISTER_OPEN_WITH` before `REGISTER_EXT` in `installer-hooks.nsh` so restored defaults don't leave stale `HKCU` thumbnail slots on upgrade, and added isolated test cases in `explorer-thumbnails.nsi` and `file-associations.nsi`.

## Files Changed

- `apps/readest-app/src-tauri/src/windows/explorer_thumbnails.rs`
- `apps/readest-app/src-tauri/nsis/installer-hooks.nsh`
- `apps/readest-app/src-tauri/nsis/tests/explorer-thumbnails.nsi`
- `apps/readest-app/src-tauri/nsis/tests/file-associations.nsi`
- `apps/readest-app/extensions/windows-thumbnail/src/com_provider.rs`

## Verification

- `cargo fmt --check` (`windows-thumbnail` and `src-tauri`): passed
- `cargo test` (`windows_thumbnail`): `8` passed, `0` failed, `1` ignored (`pdf::tests::renders_first_page_to_png`)
- `cargo test --lib windows::` (`src-tauri`): `13` passed, `0` failed
- `cargo clippy --lib --features cargo-clippy` (`src-tauri`) & `cargo build --release` (`windows_thumbnail`): passed
- `makensis` (`file-associations.nsi` and an `x86-unicode` build of `explorer-thumbnails.nsi`): compiled cleanly (compiled `.exe` harnesses not executed against live host registry)
- `vitest` (`src/__tests__/windows/file-associations.test.ts`): `3` passed
