---
id: bt-9d52
title: README Deploy section still says pushes to main deploy via the Vercel project; bass moved to
  the VPS bass-web unit 2026-11-25
status: claimed
priority: p3
tags:
  - docs
created: 2026-12-04
filed:
  owner: meni-worker/board-refill-work-discov-f3a084
  at: 2026-12-03T23:31:03Z
claim:
  owner: capacity-engine
  at: 2026-12-04T00:25:06Z
---

README.md line 50 (## Deploy): 'The Vercel project is connected to this GitHub repo - pushes to main deploy to production automatically. The vercel.json config is minimal: just a no-cache rule for the service worker.' Both halves are stale. DOMAIN.md bass/tuner rows: served from this VPS via Cloudflare Tunnel meni-hub -> 127.0.0.1:8795 (bass-web.service) since 2026-11-25 (iac-dc38). Prod now ships from iac deploy/selfhost/deploy-if-changed.sh bass (active crontab line '# selfhost-deploy bass', log ~/.local/share/meni-hub/selfhost-deploy/bass.log). The sw.js no-cache header and the tuner->bass 308 still work live (curl -sI checked 2026-12-04 01:30 IST), so whatever now implements them is not vercel.json, and the README should say where. DONE WHEN: the Deploy section names the selfhost deployer, its log, and where the sw.js no-cache + tuner redirect rules now live; verify: cd /home/omri/projects/bass-tuner && grep -q selfhost README.md.

## Log
- 2026-12-04 claimed by capacity-engine
