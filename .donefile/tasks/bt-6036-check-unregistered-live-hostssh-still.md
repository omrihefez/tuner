---
id: bt-6036
title: check-unregistered-live-hosts.sh still skips cname.vercel-dns records after the wildcard was
  deleted; it missed live arch-preview
status: done
priority: p3
tags:
  - monitoring
  - dns
created: 2026-12-01
filed:
  owner: meni-worker/board-refill-work-discov-2327ac
  at: 2026-11-30T23:09:04Z
done:
  at: 2026-11-30T23:23:44Z
  by: capacity-engine/worker
evidence:
  - type: commit
    value: 264aa43
    verified: 2026-11-30T23:23:44Z
  - type: test
    cmd: bash scripts/check-unregistered-live-hosts.test.sh
    exit: 0
    at: 2026-11-30T23:23:43Z
    log: evidence/bt-6036-2026-11-30T23-23-43Z-test.txt
    sha256: e6cfc73a05ee2ff5bc3b7eb23d3f551aaa94c3c82fbf97c73d1c5f893b6eb047
    bytes: 1678
  - type: note
    value: "Test 8 fails against the pre-change script (exit 0, no flag) and passes after. Live zone: no
      STALE-VERCEL-CNAME, arch-preview no longer resolves (iac-d082 landed), exit 0."
---

`scripts/check-unregistered-live-hosts.sh` deliberately ignores any Cloudflare CNAME pointing at a generic `cname.vercel-dns*.com` target (header lines ~29-36, `discover_tunnel_hosts` ~202-239). The stated reason: such a record "is indistinguishable from the wildcard's own target by content alone", and arch-preview's stale record would otherwise read as drift forever.

That premise expired on 2026-11-26 when bt-6531 deleted the `*.omrihefez.com` wildcard. There is no wildcard target left to confuse it with. Any explicit `cname.vercel-dns*` record still in the zone is now a dangling pointer at Vercel's shared ingress, with Vercel itself paused since iac-dc38 (2026-11-25).

Live proof the blind spot is hiding something real: measured 2026-12-01 01:07 IST, `curl -sI https://arch-preview.omrihefez.com/` -> HTTP/2 404 server: Vercel DEPLOYMENT_NOT_FOUND, while pete./kidai./preview.meni./a random label are all NXDOMAIN (curl exit 6). The record itself is filed for deletion as iac-d082. No monitor reported it, because this script excludes exactly that shape.

Fix: in `discover_tunnel_hosts` (or a sibling pass), report every zone CNAME whose content matches `cname.vercel-dns*.com` / `*.vercel-dns-0NN.com` as its own finding (e.g. `STALE-VERCEL-CNAME <label>`), with a small explicit allowlist for the apex, which DOMAIN.md §1 documents as a deliberate 🟠 404 row. Update the header comment so it stops citing the wildcard. Extend the companion `.test.sh` with a fixture record pointing at `cname.vercel-dns.com` and assert the script exits 1 on it. Watch it fail before the change.

DONE WHEN: the test fixture above fails the check, and against the live zone the check names arch-preview until iac-d082 lands, then goes clean.

## Log
- 2026-12-01 claimed by capacity-engine
- 2026-12-01 done by capacity-engine/worker — commit 264aa43, test `bash scripts/check-unregistered-live-hosts.test.sh` exit 0 (log: evidence/bt-6036-2026-11-30T23-23-43Z-test.txt)
