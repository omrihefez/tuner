---
id: bt-9d52
title: README Deploy section still says pushes to main deploy via the Vercel project; bass moved to
  the VPS bass-web unit 2026-11-25
status: done
priority: p3
tags:
  - docs
created: 2026-12-04
filed:
  owner: meni-worker/board-refill-work-discov-f3a084
  at: 2026-12-03T23:31:03Z
done:
  at: 2026-12-04T00:26:44Z
  by: capacity-engine/worker
evidence:
  - type: commit
    value: 96dbae0fdcd447a6d9e7ca5a12909b78e2c54a02
    verified: 2026-12-04T00:26:44Z
  - type: test
    cmd: cd /home/omri/projects/bass-tuner && git show origin/main:README.md > /dev/null && git grep -q
      'selfhost' origin/main -- README.md && git grep -q 'serve-static.mjs' origin/main -- README.md
      && git grep -q 'bass.log' origin/main -- README.md
    exit: 0
    at: 2026-12-04T00:26:44Z
    log: evidence/bt-9d52-2026-12-04T00-26-44Z-test.txt
    sha256: 7871540ad05a00c853f54bb00c23a27d25d78b25221ac4e39abe4acaf199fe66
    bytes: 244
---

README.md line 50 (## Deploy): 'The Vercel project is connected to this GitHub repo - pushes to main deploy to production automatically. The vercel.json config is minimal: just a no-cache rule for the service worker.' Both halves are stale. DOMAIN.md bass/tuner rows: served from this VPS via Cloudflare Tunnel meni-hub -> 127.0.0.1:8795 (bass-web.service) since 2026-11-25 (iac-dc38). Prod now ships from iac deploy/selfhost/deploy-if-changed.sh bass (active crontab line '# selfhost-deploy bass', log ~/.local/share/meni-hub/selfhost-deploy/bass.log). The sw.js no-cache header and the tuner->bass 308 still work live (curl -sI checked 2026-12-04 01:30 IST), so whatever now implements them is not vercel.json, and the README should say where. DONE WHEN: the Deploy section names the selfhost deployer, its log, and where the sw.js no-cache + tuner redirect rules now live; verify: cd /home/omri/projects/bass-tuner && grep -q selfhost README.md.

## Log
- 2026-12-04 claimed by capacity-engine
- 2026-12-04 done by capacity-engine/worker — commit 96dbae0fdcd4, test `cd /home/omri/projects/bass-tuner && git show origin/main:README.md > /dev/null && git grep -q 'selfhost' origin/main -- README.md && git grep -q 'serve-static.mjs' origin/main -- README.md && git grep -q 'bass.log' origin/main -- README.md` exit 0 (log: evidence/bt-9d52-2026-12-04T00-26-44Z-test.txt)
- 2026-12-06 capacity-engine reclaimed worktree /mnt/HC_Volume_106231699/worktrees/bass-tuner-worktrees/bt-9d52-readme-deploy [hotfix/bt-9d52-readme-deploy] (owning session gone) — the branch and its commits are untouched; recreate with `git worktree add /mnt/HC_Volume_106231699/worktrees/bass-tuner-worktrees/bt-9d52-readme-deploy -b hotfix/bt-9d52-readme-deploy` if this is still in progress.
