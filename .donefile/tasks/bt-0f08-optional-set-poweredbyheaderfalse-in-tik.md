---
id: bt-0f08
title: "Optional: set poweredByHeader:false in tik-next next.config"
status: done
priority: p3
tags:
  - security
created: 2026-12-01
filed:
  owner: capacity-engine
  at: 2026-12-01T12:32:44Z
reported: 2026-12-01
activation: deploy tik-next (docker/cron build from main); then curl -sI
  https://tik.omrihefez.com/login must lack x-powered-by
merged:
  at: 2026-12-01T12:34:45Z
  by: capacity-engine
done:
  at: 2026-12-01T12:50:07Z
  by: capacity-engine/worker
evidence:
  - type: test
    cmd: "git -C /home/omri/projects/tik-next grep -n 'poweredByHeader: false' origin/main --
      next.config.ts"
    exit: 0
    at: 2026-12-01T12:34:45Z
    log: evidence/bt-0f08-2026-12-01T12-34-45Z-test.txt
    sha256: 1827e942c7cb0e6419e600942b644ca50ea4b59edaa47427734a2eff9d27befd
    bytes: 157
  - type: note
    value: tik-next a93c58f on origin/main (no tik-next alias here, so no --commit). Text-only evidence;
      typecheck skipped (no node_modules). Not yet deployed.
  - type: live
    cmd: 'h=$(curl -sI https://tik.omrihefez.com/login) && echo "$h" | grep -qi "^HTTP/2 200" && echo
      "$h" | grep -qi "^x-frame-options: DENY" && N=$(echo "$h" | grep -ci "^x-powered-by"; true) &&
      [ "$N" = "0" ]'
    exit: 0
    at: 2026-12-01T12:50:07Z
    log: evidence/bt-0f08-2026-12-01T12-50-07Z-live.txt
    sha256: e05332443767300a204672c2b885b3bf76bb2db37eb6fb5480d4dcc173c8142c
    bytes: 205
---

Why this is worth doing (from the reporting worker's own FOLLOW-UP line): curl -I https://tik.omrihefez.com/login still returns x-powered-by: Next.js; the old Vercel edge stripped it, Cloudflare doesn't

<!-- capacity-engine: provenance, not part of the finding -->
UNVERIFIED CLAIM — auto-filed by the capacity engine from a worker's FOLLOW-UP line. The title above is that worker's own belief at the end of a session, written once, never checked by anything else: a well-formed, confident sentence can still be flatly wrong. Verify it against this repo's CURRENT state before doing anything else, then scope it before claiming (ce-916b).

Discovered while working bt-e618, session `decide-whether-baseline--130bc0`, dispatched on bass-tuner.
See 'reported' in this task's frontmatter for the date this finding was originally observed — read any relative time in the title above ("this morning", "currently", "still", "right now") as dated from THAT day, not from when this task was filed.
That task's report closed DONE (commit dbce763).

DONE WHEN: the finding above is either fixed and verified, or shown not to be real — say which in the closing evidence.

## Log
- 2026-12-01 claimed by capacity-engine
- 2026-12-01 merged by capacity-engine — test `git -C /home/omri/projects/tik-next grep -n 'poweredByHeader: false' origin/main -- next.config.ts` exit 0 (log: evidence/bt-0f08-2026-12-01T12-34-45Z-test.txt) — activation-gated, needs --live "<cmd>" evidence proving the deployed/running surface picked up the change (activation: deploy tik-next (docker/cron build from main); then curl -sI https://tik.omrihefez.com/login must lack x-powered-by)
- 2026-12-01 promoted merged -> done by capacity-engine/worker — live `h=$(curl -sI https://tik.omrihefez.com/login) && echo "$h" | grep -qi "^HTTP/2 200" && echo "$h" | grep -qi "^x-frame-options: DENY" && N=$(echo "$h" | grep -ci "^x-powered-by"; true) && [ "$N" = "0" ]` exit 0 (log: evidence/bt-0f08-2026-12-01T12-50-07Z-live.txt)
