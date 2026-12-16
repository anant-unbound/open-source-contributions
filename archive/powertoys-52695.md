# `microsoft/PowerToys` — PR #52695 (Archived)

- **Repository:** [microsoft/PowerToys](https://github.com/microsoft/PowerToys)
- **Pull Request:** [#52695 — Fix CmdPal Win32 shortcut deduplication and watcher sync](https://github.com/microsoft/PowerToys/pull/52695)
- **Related Issue:** [#47942](https://github.com/microsoft/PowerToys/issues/47942)
- **Status:** **Closed without merge** (December 10, 2026)
- **Maintainer Context:** Core contributor `@jiripolasek` noted a set of PRs was already open to refactor the built-in Apps extension in CmdPal.
- **Diff Size:** `+495 / -109` across 4 C# files

---

## Problem Investigated

1. Updating a `.lnk` shortcut or deleting its target executable left stale entries in `Win32ProgramRepository`, causing duplicate launcher icons.
2. Deleting one collapsed duplicate shortcut in `HandleAppDeleted` could remove another surviving installation.
3. `Win32Program.All` merged parallel directory scans in completion order before deduplicating, making which copy survived non-deterministic.

## Implemented Changes

- Updated `Win32ProgramRepository.HandleAppChanged` to remove existing entries matching `LnkFilePath` or `UniqueIdentifier` before re-indexing changed shortcuts.
- Guarded `GetStaleAppWithSameNameAndExecutable` in `HandleAppDeleted` to verify whether another installation's source file still exists on disk and promote any surviving Start Menu/Desktop shortcut (`TryAddSurvivingProgram`).
- Made `_isDirty` `volatile`, scoped `_eventHandlingQueue` per instance, and added an internal testable constructor seam.
- Updated `Win32Program.All` to sort by deterministic source priority (`Custom` → `StartMenu` → `Desktop` → `Registry` → `RunCommand`) before `DeduplicatePrograms`.

## Verification

- Added 7 new unit tests in `Win32ProgramRepositoryTests.cs` and 1 unit test in `Win32ProgramTests.cs` (`Microsoft.CmdPal.Ext.Apps.UnitTests`: `92/92` passing, 0 errors/warnings).
