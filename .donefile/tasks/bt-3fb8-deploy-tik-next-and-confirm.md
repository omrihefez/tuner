---
id: bt-3fb8
title: Deploy tik-next and confirm x-powered-by is gone from /login
status: claimed
priority: p3
tags:
  - security
created: 2026-12-01
filed:
  owner: capacity-engine
  at: 2026-12-01T12:38:28Z
reported: 2026-12-01
claim:
  owner: capacity-engine
  at: 2026-12-01T12:57:47Z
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
