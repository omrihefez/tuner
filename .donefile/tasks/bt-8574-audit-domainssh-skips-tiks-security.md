---
id: bt-8574
title: "audit-domains.sh skips tik's security-header baseline since its VPS move: pin is still in
  VERCEL_CHECK_PATHS"
status: claimed
priority: p2
tags:
  - security
  - monitoring
created: 2026-12-01
filed:
  owner: meni-worker/board-refill-work-discov-29d664
  at: 2026-12-01T11:12:39Z
claim:
  owner: capacity-engine
  at: 2026-12-01T11:22:31Z
---

tik.omrihefez.com moved off Vercel to the VPS (iac-3089; live check 2026-12-01: served via Cloudflare, no x-vercel headers). DOMAIN.md now classifies it non-Vercel, so `scripts/audit-domains.sh` routes it through the non-Vercel loop. But its only pin is still in `VERCEL_CHECK_PATHS` ([tik]="/login", line ~256), and it has no entry in `NONVERCEL_CHECK_PATHS` (lines ~199-205). Result, every daily run since the move:

    SKIP   tik.omrihefez.com -> live in the registry but not Vercel-hosted; Deployment-Protection drift does not apply; security-header baseline also skipped: security-header baseline not yet assessed for this host

(`~/.cache/bass-tuner-domain-audit.log`, 2026-12-01 06:10 run.) So tik, an auth surface with Google sign-in, gets NO CSP / XFO / nosniff / Referrer-Policy / Cache-Control / HSTS / COOP / CORP baseline at all. bt-999e already fixed the matching gap in check-tunnel-liveness.sh (494b76f) but not this one.

Today the headers happen to be fine (curl -I https://tik.omrihefez.com/login: CSP with nonce, XFO DENY, nosniff, HSTS preload, COOP/CORP same-origin), so this is a coverage gap, not a live defect. Side note: /login also sends `x-powered-by: Next.js`, which the old Vercel edge used to strip. Decide whether the baseline should flag that.

DONE WHEN: `[tik]="/login"` is in NONVERCEL_CHECK_PATHS, the dead VERCEL_CHECK_PATHS entry is removed, and the next audit-domains run prints OK lines for tik.omrihefez.com/login (security headers + HSTS) instead of the SKIP above. Evidence that can fail: run the script with tik's pin removed and confirm the SKIP returns.

## Log
- 2026-12-01 claimed by capacity-engine
