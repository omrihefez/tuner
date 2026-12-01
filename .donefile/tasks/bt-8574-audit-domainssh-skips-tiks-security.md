---
id: bt-8574
title: "audit-domains.sh skips tik's security-header baseline since its VPS move: pin is still in
  VERCEL_CHECK_PATHS"
status: done
priority: p2
tags:
  - security
  - monitoring
created: 2026-12-01
filed:
  owner: meni-worker/board-refill-work-discov-29d664
  at: 2026-12-01T11:12:39Z
done:
  at: 2026-12-01T11:30:01Z
  by: capacity-engine/worker
evidence:
  - type: commit
    value: 17fc06b
    verified: 2026-12-01T11:30:01Z
  - type: test
    cmd: cd /home/omri/projects/bass-tuner && bash scripts/audit-domains.test.sh | tail -1
    exit: 0
    at: 2026-12-01T11:29:31Z
    log: evidence/bt-8574-2026-12-01T11-29-31Z-test.txt
    sha256: 39f8806fa86dce872bd74997297517306150295a3fcb0e35b98e1c9048aeac74
    bytes: 106
  - type: live
    cmd: cd /home/omri/projects/bass-tuner && bash scripts/audit-domains.sh 2>&1 | grep -n
      '^OK     tik.omrihefez.com/login -> 200 (security headers present)'
    exit: 0
    at: 2026-12-01T11:29:31Z
    log: evidence/bt-8574-2026-12-01T11-29-31Z-live.txt
    sha256: 57a220630a60426581b8511354df1f3b5aa92d5a34a33ceec63670144883b64e
    bytes: 221
  - type: note
    value: Daily cron runs scripts/audit-domains.sh from the main checkout (ff'd to 17fc06b), so it is
      live on merge; live probe runs it fresh. Control on pre-fix script printed the SKIP.
      x-powered-by not flagged (left as-is).
---

tik.omrihefez.com moved off Vercel to the VPS (iac-3089; live check 2026-12-01: served via Cloudflare, no x-vercel headers). DOMAIN.md now classifies it non-Vercel, so `scripts/audit-domains.sh` routes it through the non-Vercel loop. But its only pin is still in `VERCEL_CHECK_PATHS` ([tik]="/login", line ~256), and it has no entry in `NONVERCEL_CHECK_PATHS` (lines ~199-205). Result, every daily run since the move:

    SKIP   tik.omrihefez.com -> live in the registry but not Vercel-hosted; Deployment-Protection drift does not apply; security-header baseline also skipped: security-header baseline not yet assessed for this host

(`~/.cache/bass-tuner-domain-audit.log`, 2026-12-01 06:10 run.) So tik, an auth surface with Google sign-in, gets NO CSP / XFO / nosniff / Referrer-Policy / Cache-Control / HSTS / COOP / CORP baseline at all. bt-999e already fixed the matching gap in check-tunnel-liveness.sh (494b76f) but not this one.

Today the headers happen to be fine (curl -I https://tik.omrihefez.com/login: CSP with nonce, XFO DENY, nosniff, HSTS preload, COOP/CORP same-origin), so this is a coverage gap, not a live defect. Side note: /login also sends `x-powered-by: Next.js`, which the old Vercel edge used to strip. Decide whether the baseline should flag that.

DONE WHEN: `[tik]="/login"` is in NONVERCEL_CHECK_PATHS, the dead VERCEL_CHECK_PATHS entry is removed, and the next audit-domains run prints OK lines for tik.omrihefez.com/login (security headers + HSTS) instead of the SKIP above. Evidence that can fail: run the script with tik's pin removed and confirm the SKIP returns.

## Log
- 2026-12-01 claimed by capacity-engine
- 2026-12-01 done by capacity-engine/worker — commit 17fc06b, test `cd /home/omri/projects/bass-tuner && bash scripts/audit-domains.test.sh | tail -1` exit 0 (log: evidence/bt-8574-2026-12-01T11-29-31Z-test.txt), live `cd /home/omri/projects/bass-tuner && bash scripts/audit-domains.sh 2>&1 | grep -n '^OK     tik.omrihefez.com/login -> 200 (security headers present)'` exit 0 (log: evidence/bt-8574-2026-12-01T11-29-31Z-live.txt)
