# `readest/readest` — PR #10211

- **Repository:** [readest/readest](https://github.com/readest/readest)
- **Pull Request:** [#10211 — `fix(windows): avoid shadowing thumbnail handlers for non-Readest defaults (#10210)`](https://github.com/readest/readest/pull/10211)
- **Fixes:** [#10210](https://github.com/readest/readest/issues/10210) (authored)
- **Status:** **Merged** (December 31, 2026 — merge commit `1543e4434ef7a152a229097a1887cc00ebc38713`)
- **Diff Size:** `+368 / -254` across 4 files

---

## Problem

Enabling **Use Readest for File Explorer thumbnails** on Windows wrote Readest's `IThumbnailProvider` CLSID (`{A1B2C3D4-E5F6-7890-ABCD-EF1234567890}`) under `HKCU\Software\Classes\.<ext>\ShellEx\{e357fccd-a995-4576-b01f-234630154e96}` whenever that slot was empty. Because Explorer prefers `IThumbnailProvider` over `IExtractImage` and does not fall back when a handler fails, files whose default app was another reader (e.g., `.cbz`/`.cbr` with CBX Shell or `.pdf` with Edge/SumatraPDF) lost their thumbnails (`WTS_E_FAILEDEXTRACTION` / `0x8004B200`).

## Solution

- Checked both `IThumbnailProvider` (`{e357fccd-...}`) and `IExtractImage` (`{BB2E617C-...}`) across `.<ext>`, `SystemFileAssociations\.<ext>`, and the active ProgID in `explorer_thumbnails.rs` and `installer-hooks.nsh`.
- Collaborated with maintainer `@chrox`, who refined the final approach (`783b0861`) to register `ShellEx\{e357fccd-...}` exclusively on Readest's own file classes (`Readest.<ext>`, skipping `.txt` and unsupported `.md`) when no competing handler exists on their extensions, never writing to `.<ext>` directly, and cleaning up stale per-user `.<ext>` thumbnail slots on save, upgrade, disable, and uninstall.
- Updated `apps/readest-app/extensions/windows-thumbnail/README.md`, `installer-hooks.nsh`, `explorer_thumbnails.rs`, and `explorer-thumbnails.nsi` tests covering competing `IExtractImage` handlers and extension-slot cleanup.

## Verification

- Maintainer verified on Windows 11 (`26100`): toggled the setting in-app, compared Explorer thumbnails against `main`, ran the installer hook over an installed `0.12.26` with thumbnails enabled, and ran the uninstall hook.
- `enable_registers_on_readest_classes_and_never_on_an_extension` (`explorer_thumbnails.rs`) and `explorer-thumbnails.nsi` both fail on `main` and pass on the PR branch (`PR gate`, `CI gate`, and `CodeQL gate` passed before merge).
