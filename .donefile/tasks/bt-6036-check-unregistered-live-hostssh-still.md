---
id: bt-6036
title: check-unregistered-live-hosts.sh still skips cname.vercel-dns records after the wildcard was
  deleted; it missed live arch-preview
status: claimed
priority: p3
tags:
  - monitoring
  - dns
created: 2026-12-01
filed:
  owner: meni-worker/board-refill-work-discov-2327ac
  at: 2026-11-30T23:09:04Z
claim:
  owner: capacity-engine
  at: 2026-11-30T23:20:07Z
---

`scripts/check-unregistered-live-hosts.sh` deliberately ignores any Cloudflare CNAME pointing at a generic `cname.vercel-dns*.com` target (header lines ~29-36, `discover_tunnel_hosts` ~202-239). The stated reason: such a record "is indistinguishable from the wildcard's own target by content alone", and arch-preview's stale record would otherwise read as drift forever.

That premise expired on 2026-11-26 when bt-6531 deleted the `*.omrihefez.com` wildcard. There is no wildcard target left to confuse it with. Any explicit `cname.vercel-dns*` record still in the zone is now a dangling pointer at Vercel's shared ingress, with Vercel itself paused since iac-dc38 (2026-11-25).

Live proof the blind spot is hiding something real: measured 2026-12-01 01:07 IST, `curl -sI https://arch-preview.omrihefez.com/` -> HTTP/2 404 server: Vercel DEPLOYMENT_NOT_FOUND, while pete./kidai./preview.meni./a random label are all NXDOMAIN (curl exit 6). The record itself is filed for deletion as iac-d082. No monitor reported it, because this script excludes exactly that shape.

Fix: in `discover_tunnel_hosts` (or a sibling pass), report every zone CNAME whose content matches `cname.vercel-dns*.com` / `*.vercel-dns-0NN.com` as its own finding (e.g. `STALE-VERCEL-CNAME <label>`), with a small explicit allowlist for the apex, which DOMAIN.md §1 documents as a deliberate 🟠 404 row. Update the header comment so it stops citing the wildcard. Extend the companion `.test.sh` with a fixture record pointing at `cname.vercel-dns.com` and assert the script exits 1 on it. Watch it fail before the change.

DONE WHEN: the test fixture above fails the check, and against the live zone the check names arch-preview until iac-d082 lands, then goes clean.

## Log
- 2026-12-01 claimed by capacity-engine
