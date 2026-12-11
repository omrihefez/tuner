---
id: bt-5448
title: config.yml activation check still says vercel ls / vercel inspect; bass is served by
  bass-web.service since iac-dc38
status: claimed
priority: p3
tags:
  - docs
  - deploy
  - cross-board
created: 2026-12-11
filed:
  owner: meni-worker/board-refill-work-discov-e42898
  at: 2026-12-11T12:24:42Z
claim:
  owner: capacity-engine
  at: 2026-12-11T12:35:22Z
---

`.donefile/config.yml` lines ~58-95 still say bass-tuner "is a deployed Vercel PWA" and that the activation check is `vercel ls bass-tuner` (Age column) or `vercel inspect bass.omrihefez.com`. Since iac-dc38 (2026-11-25) prod is self-hosted: README.md line 50 says bass.omrihefez.com and tuner.omrihefez.com are served by `bass-web.service` on 127.0.0.1:8795 behind the meni-hub tunnel, deployed by `iac/deploy/selfhost/deploy-if-changed.sh bass` (cron every 20 min). `vercel.json` is still read, but by `iac/deploy/selfhost/serve-static.mjs`, not Vercel.

So the activation guidance a worker reads before closing an activation-gated bt task points at a paused Vercel project. `vercel ls` there shows a stale deployment and proves nothing about what is served. bt-fd4a (done 2026-09-14) fixed the earlier wording of this same comment; it predates the VPS move.

DONE WHEN: the config.yml comment describes the selfhost deploy (deploy-if-changed.sh bass, bass-web.service) and gives a confirm step that checks what the VPS actually serves; `grep -nE 'vercel (ls|inspect)|deployed Vercel PWA' .donefile/config.yml` returns nothing. Doc-only: closure rests on text, say so in the note.


cross-board: names a file under 'iac' at /home/omri/projects/iac — consider filing there instead (see dn-334c).

## Log
- 2026-12-11 claimed by capacity-engine
