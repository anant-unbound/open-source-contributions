# `taskforcesh/bullmq` — PR #5256

- **Repository:** [taskforcesh/bullmq](https://github.com/taskforcesh/bullmq)
- **Pull Request:** [#5256 — `fix(flow-producer): propagate child errors in add and map addBulk ids per entry`](https://github.com/taskforcesh/bullmq/pull/5256)
- **Addresses:** [#5147](https://github.com/taskforcesh/bullmq/issues/5147) (partially)
- **Status:** **Open** (Submitted November 30, 2026; rebased onto `master` December 31, 2026 — awaiting CI approval)
- **Diff Size:** `+328 / -16` across 2 files

---

## Problem

1. `FlowProducer.add()` only checked `results[0]` (the root entry) returned by `this.backend.addFlow(entries)` and silently ignored errors or negative error codes on child/descendant entries—allowing `add()` to resolve even when a child job failed to store.
2. `FlowProducer.addBulk()` indexed `results[index]` by tree index (`0..jobsTrees.length - 1`) rather than entry index, causing returned `jobId`s to map to the wrong `Job` whenever an earlier flow tree contained children.

## Solution

- Tracked each `FlowJobEntry` → `Job` association in a `WeakMap` inside `collectFlowEntry` without altering any `protected` method signatures.
- Updated `FlowProducer.add()` to inspect all `results` entries and throw on any `err` or negative error code (using the failing entry's `parentKey` when translating error codes, while preserving existing resolution for child `ErrorCode.ParentJobCannotBeReplaced` / `-7`).
- Updated `FlowProducer.addBulk()` to resolve each returned `jobId` back to its corresponding `Job` via the entry mapping while preserving partial-failure behavior.
- Audited sister runtime ports for the PR's Port Impact Checklist: noted that `python/bullmq/flow_producer.py` (`add()`) still checks only `results[0]`, whereas Elixir, Rust, and .NET already inspect child failures.

## Files Changed

- `src/classes/flow-producer.ts`
- `tests/flow-producer.test.ts`

## Verification

- `vitest run tests/flow-producer.test.ts` (`7/7` passing with mocked `IQueueBackend`), `eslint`, `prettier`, `tsc --noEmit --ignoreDeprecations 5.0`, and `madge --circular` passing locally.
