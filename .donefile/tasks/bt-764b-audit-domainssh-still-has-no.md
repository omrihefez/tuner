---
id: bt-764b
title: audit-domains.sh still has no VPS-host branch (header/CSP checks run via the Vercel SUBS loop
  for moved hosts)
status: claimed
priority: p3
tags:
  - monitoring
created: 2026-12-01
filed:
  owner: capacity-engine
  at: 2026-12-01T12:11:53Z
reported: 2026-12-01
claim:
  owner: capacity-engine
  at: 2026-12-01T12:12:48Z
---

Named in the finding: audit-domains.sh, header/csp

Why this is worth doing (from the reporting worker's own FOLLOW-UP line): moved hosts now derive as non-vercel, so confirm audit-domains' vercel-only checks no longer apply to them

<!-- capacity-engine: provenance, not part of the finding -->
UNVERIFIED CLAIM — auto-filed by the capacity engine from a worker's FOLLOW-UP line. The title above is that worker's own belief at the end of a session, written once, never checked by anything else: a well-formed, confident sentence can still be flatly wrong. Verify it against this repo's CURRENT state before doing anything else, then scope it before claiming (ce-916b).

Discovered while working bt-85db, session `derive-registry-hosts-cl-9f7c8d`, dispatched on bass-tuner.
See 'reported' in this task's frontmatter for the date this finding was originally observed — read any relative time in the title above ("this morning", "currently", "still", "right now") as dated from THAT day, not from when this task was filed.
Board choice is a GUESS: this follow-up names a file but the engine could not match it to exactly one board's repo, so it stayed on the dispatching board rather than being routed. Verify it belongs here before working it — it may need re-filing on the board that actually owns the named file (ce-3b8d).
That task's report closed DONE (commit a808cac).

DONE WHEN: the finding above is either fixed and verified, or shown not to be real — say which in the closing evidence.

## Log
- 2026-12-01 claimed by capacity-engine
