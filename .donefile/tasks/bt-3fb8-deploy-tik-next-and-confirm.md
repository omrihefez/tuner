---
id: bt-3fb8
title: Deploy tik-next and confirm x-powered-by is gone from /login
status: done
priority: p3
tags:
  - security
created: 2026-12-01
filed:
  owner: capacity-engine
  at: 2026-12-01T12:38:28Z
reported: 2026-12-01
done:
  at: 2026-12-01T12:58:29Z
  by: capacity-engine/worker
evidence:
  - type: test
    cmd: H=$(curl -sfI https://tik.omrihefez.com/login) && N=$(printf '%s\n' "$H" | grep -ic
      '^x-powered-by' || true) && [ "$N" = "0" ] && printf '%s' "$H" | grep -q '^HTTP/.* 200'
    exit: 0
    at: 2026-12-01T12:58:29Z
    log: evidence/bt-3fb8-2026-12-01T12-58-29Z-test.txt
    sha256: c930444063fdefe0a327e31fa2235834ff991b2cc81986128d2e558bbfda90ba
    bytes: 175
  - type: live
    cmd: "cd /home/omri/projects/tik-next && git grep -n 'poweredByHeader: false' origin/main --
      next.config.ts"
    exit: 0
    at: 2026-12-01T12:58:29Z
    log: evidence/bt-3fb8-2026-12-01T12-58-29Z-live.txt
    sha256: 1525152c561f613fc68383cae7b6c4394ab715ab583fedc8106f7a3fec50506e
    bytes: 160
  - type: note
    value: "premise already dead: tik-next deployed; /login 200 with no x-powered-by at 2026-12-01 14:58
      IST; config on tik-next origin/main a93c58f (not in bass-tuner repo)"
---

Why this is worth doing (from the reporting worker's own FOLLOW-UP line): curl -sI https://tik.omrihefez.com/login still returned x-powered-by at 14:34 IST; bt-0f08 is merged, awaiting --live

<!-- capacity-engine: provenance, not part of the finding -->
UNVERIFIED CLAIM — auto-filed by the capacity engine from a worker's FOLLOW-UP line. The title above is that worker's own belief at the end of a session, written once, never checked by anything else: a well-formed, confident sentence can still be flatly wrong. Verify it against this repo's CURRENT state before doing anything else, then scope it before claiming (ce-916b).

Discovered while working bt-0f08, session `optional-set-poweredbyhe-5f1105`, dispatched on bass-tuner.
See 'reported' in this task's frontmatter for the date this finding was originally observed — read any relative time in the title above ("this morning", "currently", "still", "right now") as dated from THAT day, not from when this task was filed.
That task's report closed PARTIAL.

DONE WHEN: the finding above is either fixed and verified, or shown not to be real — say which in the closing evidence.

## Log
- 2026-12-01 claimed by capacity-engine
- 2026-12-01 done by capacity-engine/worker — test `H=$(curl -sfI https://tik.omrihefez.com/login) && N=$(printf '%s\n' "$H" | grep -ic '^x-powered-by' || true) && [ "$N" = "0" ] && printf '%s' "$H" | grep -q '^HTTP/.* 200'` exit 0 (log: evidence/bt-3fb8-2026-12-01T12-58-29Z-test.txt), live `cd /home/omri/projects/tik-next && git grep -n 'poweredByHeader: false' origin/main -- next.config.ts` exit 0 (log: evidence/bt-3fb8-2026-12-01T12-58-29Z-live.txt)
