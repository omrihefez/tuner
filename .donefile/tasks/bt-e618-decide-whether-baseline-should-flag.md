---
id: bt-e618
title: "Decide whether baseline should flag x-powered-by: Next.js on tik /login"
status: done
priority: p3
tags:
  - security
  - monitoring
created: 2026-12-01
filed:
  owner: capacity-engine
  at: 2026-12-01T11:33:02Z
reported: 2026-12-01
done:
  at: 2026-12-01T12:28:34Z
  by: capacity-engine
  waived: comment-only decision record; nothing to activate
evidence:
  - type: commit
    value: dbce763
    verified: 2026-12-01T12:28:34Z
  - type: test
    cmd: cd /home/omri/projects/bass-tuner && git grep -q 'DECISION (bt-e618' origin/main --
      scripts/audit-domains.sh && bash scripts/audit-domains.test.sh | tail -1
    exit: 0
    at: 2026-12-01T12:28:12Z
    log: evidence/bt-e618-2026-12-01T12-28-12Z-test.txt
    sha256: 0090530b7cec5f1a284877c5fb0d263469b345a7e8a68eeacb952db960323ec8
    bytes: 181
  - type: note
    value: "DECISION: do NOT flag x-powered-by. Premise live (curl -I tik.omrihefez.com/login 2026-12-01
      still returns it; Cloudflare doesn't strip). Baseline is a present-headers model; a deny-list
      check is a new FAIL class for ~zero gain since Next.js is fingerprintable via /_next/ anyway.
      Fix if wanted: poweredByHeader:false in tik-next."
---

Named in the finding: next.js

Why this is worth doing (from the reporting worker's own FOLLOW-UP line): the old Vercel edge stripped it, the VPS does not

<!-- capacity-engine: provenance, not part of the finding -->
UNVERIFIED CLAIM — auto-filed by the capacity engine from a worker's FOLLOW-UP line. The title above is that worker's own belief at the end of a session, written once, never checked by anything else: a well-formed, confident sentence can still be flatly wrong. Verify it against this repo's CURRENT state before doing anything else, then scope it before claiming (ce-916b).

Discovered while working bt-8574, session `audit-domains-sh-skips-t-2309fc`, dispatched on bass-tuner.
See 'reported' in this task's frontmatter for the date this finding was originally observed — read any relative time in the title above ("this morning", "currently", "still", "right now") as dated from THAT day, not from when this task was filed.
Board choice is a GUESS: this follow-up names a file but the engine could not match it to exactly one board's repo, so it stayed on the dispatching board rather than being routed. Verify it belongs here before working it — it may need re-filing on the board that actually owns the named file (ce-3b8d).
That task's report closed DONE (commit 17fc06b).

DONE WHEN: the finding above is either fixed and verified, or shown not to be real — say which in the closing evidence.

## Log
- 2026-12-01 claimed by capacity-engine
- 2026-12-01 done by capacity-engine — commit dbce763, test `cd /home/omri/projects/bass-tuner && git grep -q 'DECISION (bt-e618' origin/main -- scripts/audit-domains.sh && bash scripts/audit-domains.test.sh | tail -1` exit 0 (log: evidence/bt-e618-2026-12-01T12-28-12Z-test.txt) (evidence waived: comment-only decision record; nothing to activate)
