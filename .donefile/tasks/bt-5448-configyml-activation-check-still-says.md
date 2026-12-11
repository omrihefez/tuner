---
id: bt-5448
title: config.yml activation check still says vercel ls / vercel inspect; bass is served by
  bass-web.service since iac-dc38
status: done
priority: p3
tags:
  - docs
  - deploy
  - cross-board
created: 2026-12-11
filed:
  owner: meni-worker/board-refill-work-discov-e42898
  at: 2026-12-11T12:24:42Z
done:
  at: 2026-12-11T12:36:16Z
  by: capacity-engine/worker
  waived: doc-only comment edit in .donefile/config.yml; no served surface changed
evidence:
  - type: commit
    value: f23ac0d
    verified: 2026-12-11T12:36:16Z
  - type: test
    cmd: cd /home/omri/projects/bass-tuner && N=$(git grep -cE 'vercel (ls|inspect)|deployed Vercel PWA'
      origin/main -- .donefile/config.yml | wc -c); [ "$N" = 0 ] && git grep -n
      'deploy-if-changed.sh bass' origin/main -- .donefile/config.yml
    exit: 0
    at: 2026-12-11T12:36:16Z
    log: evidence/bt-5448-2026-12-11T12-36-16Z-test.txt
    sha256: 643e6138ab4b2d6b4c0029351f9d8d7f1865b6bfc5ca39fd12fc5d46cc09768d
    bytes: 347
  - type: note
    value: "doc-only: closure rests on text"
---

`.donefile/config.yml` lines ~58-95 still say bass-tuner "is a deployed Vercel PWA" and that the activation check is `vercel ls bass-tuner` (Age column) or `vercel inspect bass.omrihefez.com`. Since iac-dc38 (2026-11-25) prod is self-hosted: README.md line 50 says bass.omrihefez.com and tuner.omrihefez.com are served by `bass-web.service` on 127.0.0.1:8795 behind the meni-hub tunnel, deployed by `iac/deploy/selfhost/deploy-if-changed.sh bass` (cron every 20 min). `vercel.json` is still read, but by `iac/deploy/selfhost/serve-static.mjs`, not Vercel.

So the activation guidance a worker reads before closing an activation-gated bt task points at a paused Vercel project. `vercel ls` there shows a stale deployment and proves nothing about what is served. bt-fd4a (done 2026-09-14) fixed the earlier wording of this same comment; it predates the VPS move.

DONE WHEN: the config.yml comment describes the selfhost deploy (deploy-if-changed.sh bass, bass-web.service) and gives a confirm step that checks what the VPS actually serves; `grep -nE 'vercel (ls|inspect)|deployed Vercel PWA' .donefile/config.yml` returns nothing. Doc-only: closure rests on text, say so in the note.


cross-board: names a file under 'iac' at /home/omri/projects/iac — consider filing there instead (see dn-334c).

## Log
- 2026-12-11 claimed by capacity-engine
- 2026-12-11 done by capacity-engine/worker — commit f23ac0d, test `cd /home/omri/projects/bass-tuner && N=$(git grep -cE 'vercel (ls|inspect)|deployed Vercel PWA' origin/main -- .donefile/config.yml | wc -c); [ "$N" = 0 ] && git grep -n 'deploy-if-changed.sh bass' origin/main -- .donefile/config.yml` exit 0 (log: evidence/bt-5448-2026-12-11T12-36-16Z-test.txt) (evidence waived: doc-only comment edit in .donefile/config.yml; no served surface changed)
- 2026-12-11 capacity-engine reclaimed worktree /mnt/HC_Volume_106231699/worktrees/bass-tuner-worktrees/bt-5448-config-selfhost [hotfix/bt-5448-config-selfhost] (branch merged to default, owning session gone) — the branch and its commits are untouched; recreate with `git worktree add /mnt/HC_Volume_106231699/worktrees/bass-tuner-worktrees/bt-5448-config-selfhost -b hotfix/bt-5448-config-selfhost` if this is still in progress.
