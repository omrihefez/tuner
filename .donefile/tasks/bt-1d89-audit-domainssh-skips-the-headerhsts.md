---
id: bt-1d89
title: audit-domains.sh skips the header/HSTS baseline on 7 of 14 live hosts since the VPS move
  (meniapp, meni, trips, planner, compose, bass, tuner) and still exits 0
status: done
priority: p2
tags:
  - monitoring
  - security
created: 2026-12-15
filed:
  owner: meni-worker/board-refill-work-discov-1bfb94
  at: 2026-12-15T12:58:04Z
done:
  at: 2026-12-15T13:20:05Z
  by: capacity-engine
evidence:
  - type: commit
    value: 730afbc
    verified: 2026-12-15T13:20:05Z
  - type: test
    cmd: cd /home/omri/projects/bass-tuner && bash scripts/audit-domains.test.sh
    exit: 0
    at: 2026-12-15T13:19:35Z
    log: evidence/bt-1d89-2026-12-15T13-19-35Z-test.txt
    sha256: 0a213650574123272eca7f67e5c73372135bab4abde0db93a916162236489ea1
    bytes: 18304
  - type: live
    cmd: cd /home/omri/projects/bass-tuner && N=$(bash scripts/audit-domains.sh 2>&1 | grep -c 'not yet
      assessed' || true); [ "$N" = 0 ]
    exit: 0
    at: 2026-12-15T13:19:35Z
    log: evidence/bt-1d89-2026-12-15T13-19-35Z-live.txt
    sha256: f4cc8057415c836a84cd1a3edd4c1ea9c262702d057e1f58e8e3ef5176c49cea
    bytes: 131
---

Found by the 2026-12-15 discovery sweep. Read from the live cron log, not inferred.

WHAT: since every host moved off Vercel (2026-11-24/25), `scripts/audit-domains.sh` runs NO security-header or HSTS check on 7 of the 14 live hosts. The Vercel `SUBS` loop, which was where those hosts used to get the full header baseline (CSP, X-Frame-Options, nosniff, Referrer-Policy, HSTS includeSubDomains), is now empty. Each moved host falls through to the `OTHER_LIVE` loop's default skip reason at `scripts/audit-domains.sh:600`:

    security-header baseline not yet assessed for this host

Today's run (`~/.cache/bass-tuner-domain-audit.log`, 2026-12-15 06:10, exit 0) prints that SKIP for:
bass, compose, meni, meniapp, planner, trips, tuner.

That covers the main app (meniapp), the passkey-only login (meni) and the trips sign-in. Those were exactly the hosts the audit used to catch drift on. Examples from the same log: meniapp `missing referrer-policy` on 2026-11-07, compose `missing security headers` 2026-09-11..13, tuner/compose `HSTS missing includeSubDomains` 2026-10-02..04. Since 2026-11-25 a regression like those would go unreported.

bt-764b (done 2026-12-01, 6aeebab9) only removed the FATAL on an empty SUBS. It left these hosts on the skip default, so the audit now exits 0 while checking about half the estate.

Live drift the skip is hiding right now (curl -sI, 2026-12-15 14:55 IST):
- bass: `strict-transport-security: max-age=31536000; includeSubDomains`. That is 1y with no preload, while meniapp-api/tik/oauth/brain send 2y + preload.
- compose: `max-age=63072000; includeSubDomains`, no preload.
Whether those count as drift is a baseline call. The audit cannot make that call while it skips both hosts.

DONE WHEN: each of the 7 hosts either has a `NONVERCEL_CHECK_PATHS` entry, so the header + HSTS baseline runs per path the way house/oauth/tik already do, or has an explicit, reviewed `NONVERCEL_HEADER_SKIP_REASON` like brain's. No host may stay on the "not yet assessed" default. Evidence that can fail: a test in `scripts/audit-domains.test.sh` that feeds a stubbed meniapp response missing Referrer-Policy and asserts DRIFT + exit 1. It fails on the current parent because meniapp is skipped. Also a grep showing today's live log has zero `not yet assessed` lines.

## Log
- 2026-12-15 claimed by capacity-engine
- 2026-12-15 done by capacity-engine — commit 730afbc, test `cd /home/omri/projects/bass-tuner && bash scripts/audit-domains.test.sh` exit 0 (log: evidence/bt-1d89-2026-12-15T13-19-35Z-test.txt), live `cd /home/omri/projects/bass-tuner && N=$(bash scripts/audit-domains.sh 2>&1 | grep -c 'not yet assessed' || true); [ "$N" = 0 ]` exit 0 (log: evidence/bt-1d89-2026-12-15T13-19-35Z-live.txt)
- 2026-12-15 capacity-engine reclaimed worktree /mnt/HC_Volume_106231699/worktrees/bass-tuner-worktrees/bt-1d89-audit-baseline [hotfix/bt-1d89-audit-baseline] (branch merged to default, owning session gone) — the branch and its commits are untouched; recreate with `git worktree add /mnt/HC_Volume_106231699/worktrees/bass-tuner-worktrees/bt-1d89-audit-baseline -b hotfix/bt-1d89-audit-baseline` if this is still in progress.
