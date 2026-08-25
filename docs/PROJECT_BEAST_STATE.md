# Project Beast State

Last updated: 2026-08-24

## Public repository policy

This repository is public. Only public-facing assets, public loaders, website files, documentation, and intentionally public release material belong here.

**Never commit:**
- PB_ADMIN_SECRET
- Premium buyer keys
- Cloudflare secrets/tokens
- Payment/private account data
- Readable Premium master source
- Any private hardening keys or internal-only release material

## Current releases

### Free
- Status: FINAL / LIVE
- Current release: v2.1
- Public loader: `free-loader.lua`
- Authentication: Cloudflare Worker + Work.ink key validation
- Stable branch: `release/free-v2.1`
- Future fixes: v2.1.1
- Future feature release: v2.2.0

### Premium
- Status: v1.0.0-dev / pre-release
- Basis: Final DEV Project Beast build
- Authentication: Cloudflare Worker + lifetime KV licenses
- KV binding name: `PREMIUM_KEYS`
- Admin secret binding name: `PB_ADMIN_SECRET`
- Valid key flow: runtime-confirmed working
- Invalid/fake key rejection: runtime-confirmed working
- Server-hop auto-inject: re-authenticates through the Premium Worker instead of embedding the readable source
- Admin key dashboard: built; awaiting final live dashboard confirmation
- Final hardening/obfuscation: not yet frozen

## Current next step

1. Live-test the updated `/admin` license dashboard.
2. Confirm labels, total/active/revoked counts, search, copy/check/revoke, and masked/full-key toggle.
3. Freeze the exact readable Premium master.
4. Generate the hardened Premium v1.0.0 release from that master.
5. Syntax-check the Worker and release artifacts.
6. Runtime-test one valid Premium key and one invalid key after hardening.
7. Mark Premium v1.0.0 FINAL.

## Public endpoints

- Project website: `https://xenoglizz.github.io/project-beast-hub/`
- Free Worker loader: `https://project-beast-free.xenoglizz.workers.dev/loader`
- Premium Worker loader: `https://project-beast-premium.xenoglizz.workers.dev/loader`
- Premium admin manager: `https://project-beast-premium.xenoglizz.workers.dev/admin`
- Discord: `https://discord.com/invite/MRujmDusjC`

## Working rules

- File-first workflow: large Lua/JS files should be delivered as complete downloadable files, not giant inline chat blocks.
- Whole-file replacements are preferred over small manual patches.
- One canonical readable master per edition/version.
- Generated/hardened builds are derived from the canonical master.
- Syntax-check generated JavaScript before deployment.
- Runtime-test authentication before and after hardening.
- Keep DEV, TEST/RC, and RELEASE states separate.
- Use semantic-style version names instead of `FINAL2`, `FINAL_FIXED`, etc.

## Branches

- `main` — public current release/site state
- `dev` — ongoing public-safe development
- `release/free-v2.1` — frozen Free v2.1 public state
- `release/premium-v1-prep` — public-safe Premium release preparation only; never place readable Premium source or secrets here

## Chat handoff

If development moves to a fresh ChatGPT conversation, use this file as the compact project handoff. It should stay updated after major milestones so the full historical chat does not need to be reloaded.
