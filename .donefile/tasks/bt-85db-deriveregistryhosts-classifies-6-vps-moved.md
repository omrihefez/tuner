---
id: bt-85db
title: "derive_registry_hosts classifies 6 VPS-moved hosts as Vercel ('moved off Vercel' matches
  /Vercel/): tunnel-liveness skips bass/compose/meni/meniapp/planner/trips"
status: done
priority: p2
tags:
  - monitoring
  - reliability
  - cross-board
created: 2026-12-01
filed:
  owner: meni-worker/board-refill-work-discov-29d664
  at: 2026-12-01T11:13:16Z
done:
  at: 2026-12-01T12:06:20Z
  by: capacity-engine/worker
evidence:
  - type: commit
    value: a808cac
    verified: 2026-12-01T12:06:20Z
  - type: test
    cmd: bash scripts/lib/domain-registry.test.sh && bash scripts/check-tunnel-liveness.test.sh && bash
      -c ". scripts/lib/domain-registry.sh; o=\$(derive_registry_hosts \$HOME/meni/DOMAIN.md
      non-vercel | sort | tr \"\\n\" \" \"); [ \"\$o\" = \"bass brain compose house meni meniapp
      meniapp-api oauth planner tik tik-api tik-api-vps trips tuner \" ]"
    exit: 0
    at: 2026-12-01T12:06:20Z
    log: evidence/bt-85db-2026-12-01T12-06-20Z-test.txt
    sha256: 05c316d81d68c8d0495a710059ec617b8fad27afce6add8748a5021c2b0ad182
    bytes: 1464
  - type: note
    value: VPS/Cloudflare Tunnel marker beats 'moved off Vercel'; same change landed in meniapp
      f84488ac1 and meni-arch a7d1168. 7 moved hosts pinned (tuner alias included, so 14 not 13).
      New meniapp fixture seen red on old regex.
---

`derive_registry_hosts` decides Vercel vs non-Vercel with `is_vercel = (host ~ /Vercel/)` on DOMAIN.md's hosting column (`scripts/lib/domain-registry.sh:71`). Six hosts moved to the VPS on 2026-11-24/25, and each new hosting cell says "**this VPS via Cloudflare Tunnel** ... — moved off Vercel ...". The substring "Vercel" in "moved off Vercel" still matches, so bass, compose, meni, meniapp, planner and trips are all derived as VERCEL hosts. Only tik (whose cell never mentions Vercel) came out right.

Measured 2026-12-01:
- `~/.cache/bass-tuner-tunnel-liveness.log` 06:12 run: "all 7 non-Vercel live hosts" = brain, house, meniapp-api, oauth, tik, tik-api, tik-api-vps. The six moved hosts are absent. check-tunnel-liveness.sh (bt-8818) exists precisely to watch tunnel-fronted hosts, so the estate's main user-facing apps are now outside it.
- audit-domains.sh still runs them through the Vercel (SUBS) loop and Vercel-only logic (Deployment-Protection drift, VERCEL_CHECK_PATHS, the Vercel retired/alias skips). Today that loop happens to print OK on status + headers, so nothing is red. But a host-type decision built on a doc substring is wrong for six of seven moved hosts.
- curl -I on all six: `server: cloudflare`, no x-vercel-* headers.

The same awk lives in three byte-synced copies: bass-tuner `scripts/lib/domain-registry.sh`, meniapp `scripts/lib/domain-registry.sh:71`, meni-arch `scripts/lib/domain-registry.sh:80`. meniapp `check-domain-registry-sync.sh` alerts if they diverge, so the fix has to land in all three together, or the sync check fires.

Fix shape (pick one): match a positive VPS/tunnel marker first (e.g. `this VPS` / `Cloudflare Tunnel` means non-Vercel), or anchor on the cell's leading hosting claim rather than any mention. Add a fixture row "this VPS via Cloudflare Tunnel — moved off Vercel" to `domain-registry.test.sh` that fails on the current regex.

Related: bt-8574 (tik's header pin sits in the wrong map). Same root cause in the other direction: a host's classification flipped and its pins did not move with it. Once this is fixed, the six hosts will hit check-tunnel-liveness's UNPINNED branch and need EXPECT_PATH/EXPECT_STATUS entries.

DONE WHEN: `derive_registry_hosts ~/meni/DOMAIN.md non-vercel` lists bass, compose, meni, meniapp, planner, trips (plus the current 7); the new fixture fails on the old regex; all three copies agree (check-domain-registry-sync clean); check-tunnel-liveness pins and passes all 13.


cross-board: names a file under 'meni' at /home/omri/meni — ~/meni is undispatched — route it via ~/inbox/meni-board-queue/ instead (see dn-334c).

## Log
- 2026-12-01 claimed by capacity-engine
- 2026-12-01 done by capacity-engine/worker — commit a808cac, test `bash scripts/lib/domain-registry.test.sh && bash scripts/check-tunnel-liveness.test.sh && bash -c ". scripts/lib/domain-registry.sh; o=\$(derive_registry_hosts \$HOME/meni/DOMAIN.md non-vercel | sort | tr \"\\n\" \" \"); [ \"\$o\" = \"bass brain compose house meni meniapp meniapp-api oauth planner tik tik-api tik-api-vps trips tuner \" ]"` exit 0 (log: evidence/bt-85db-2026-12-01T12-06-20Z-test.txt)
