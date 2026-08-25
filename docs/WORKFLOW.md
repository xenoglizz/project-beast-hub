# Project Beast Development Workflow

## Goal

Keep Project Beast fast to develop, easy to recover, and hard to accidentally break.

## Standard pipeline

### 1. DEV
Work from the canonical readable master for the edition being changed.

- Make the requested change once in the readable master.
- Avoid editing hardened/packed output directly.
- Keep public and private material separated.

### 2. TEST
Generate a complete test artifact and validate it.

- Prefer a full replacement file over line-by-line patches.
- Syntax-check JavaScript/Worker builds before deployment.
- Runtime-test the exact authentication path that buyers/users will use.
- Test both success and failure paths when authentication changes.

### 3. RELEASE CANDIDATE
Freeze the readable source after testing.

Recommended naming:

- `ProjectBeast_PREMIUM_v1.0.0-rc1_READABLE.lua`
- `ProjectBeast_PREMIUM_v1.0.0-rc1_HARDENED.lua`
- `ProjectBeast_Worker_PREMIUM_v1.0.0-rc1.js`

Do not add new feature changes during final hardening unless the release candidate is reopened and tested again.

### 4. RELEASE
After the hardened build passes runtime testing:

- Mark the version FINAL.
- Preserve the readable private master.
- Preserve the hardened release artifact.
- Preserve the exact Worker used for the release.
- Update `docs/PROJECT_BEAST_STATE.md`.

## Versioning

Use predictable version numbers:

- Patch/fix: `v1.0.1`
- Feature release: `v1.1.0`
- Major redesign/incompatible release: `v2.0.0`
- Development: `v1.0.0-dev`
- Release candidate: `v1.0.0-rc1`

Avoid names such as:

- `FINAL2`
- `FINAL_REAL`
- `FINAL_FIXED_AGAIN`

## File-first ChatGPT workflow

For large Lua/JavaScript files:

1. User describes the requested change.
2. ChatGPT works from the canonical file.
3. ChatGPT produces the complete replacement artifact.
4. ChatGPT performs available syntax/static checks.
5. User receives a downloadable `.lua`, `.js`, `.txt`, or package file.
6. Only small snippets that help explain a change should be placed inline in chat.

This keeps long ChatGPT conversations responsive and makes copy/paste less error-prone.

## Repository safety

`xenoglizz/project-beast-hub` is public.

Allowed here:
- Website source
- Public loaders
- Public documentation
- Public-facing release information
- Intentionally public code

Keep elsewhere/private:
- Readable Premium master
- Premium buyer license keys
- `PB_ADMIN_SECRET`
- Cloudflare/API secrets
- Payment/account private data
- Internal hardening secrets

## Branch strategy

- `main`: current public/stable website and public assets
- `dev`: public-safe ongoing work
- `release/free-v2.1`: frozen Free v2.1 state
- `release/premium-v1-prep`: Premium public-release preparation only

For larger public changes, work on `dev` or a feature branch first, test, then merge into `main`.

## Release checklist

- [ ] Canonical readable master preserved
- [ ] Requested features/fixes runtime-tested
- [ ] Success authentication path tested
- [ ] Invalid-key path tested
- [ ] Worker JavaScript syntax checked
- [ ] No secrets embedded in public/client files
- [ ] No readable Premium source committed to the public repository
- [ ] Hardened build generated from the tested master
- [ ] Hardened build runtime-tested
- [ ] Project state document updated
- [ ] Final release artifacts archived with versioned names
