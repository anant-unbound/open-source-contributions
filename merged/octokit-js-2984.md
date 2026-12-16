# `octokit/octokit.js` — PR #2984

- **Repository:** [octokit/octokit.js](https://github.com/octokit/octokit.js)
- **Pull Request:** [#2984 — `fix(app): support OAuthApp in createNodeMiddleware`](https://github.com/octokit/octokit.js/pull/2984)
- **Resolves:** [#2854](https://github.com/octokit/octokit.js/issues/2854)
- **Status:** **Merged** (December 2, 2026) · **Released in [`v5.0.6`](https://github.com/octokit/octokit.js/releases/tag/v5.0.6)**
- **Diff Size:** `+75 / -5` across 3 files

---

## Problem

`octokit` exported both `App` and `OAuthApp`, yet `createNodeMiddleware` was re-exported directly from `@octokit/app` only. Passing an `OAuthApp` instance to `createNodeMiddleware(oauthApp)` caused:
1. A TypeScript typechecking failure because `createNodeMiddleware` only accepted `App`.
2. A runtime crash on OAuth routes:
   `TypeError: Cannot read properties of undefined (reading 'getWebFlowAuthorizationUrl')`.

## Solution

- Updated `src/app.ts` to overload `createNodeMiddleware` for both `App` and `OAuthApp` instances, delegating `OAuthApp` instances to `@octokit/oauth-app`'s `createNodeMiddleware` while preserving `@octokit/app` middleware behavior for `App`.
- Preserved full TypeScript type inference across both `App` and `OAuthApp` overloads without introducing breaking changes.

## Files Changed

- `src/app.ts`
- `test/app.test.ts`
- `test/typescript-validate.ts`

## Verification

- Added an HTTP integration test in `test/app.test.ts` exercising `createNodeMiddleware(oauthApp)`.
- Added TypeScript overload validation in `test/typescript-validate.ts`.
- Approved by maintainer `@wolfy1339` and shipped in `octokit@5.0.6`.
