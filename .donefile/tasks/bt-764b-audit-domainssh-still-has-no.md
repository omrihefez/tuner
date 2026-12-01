---
id: bt-764b
title: audit-domains.sh still has no VPS-host branch (header/CSP checks run via the Vercel SUBS loop
  for moved hosts)
status: done
priority: p3
tags:
  - monitoring
created: 2026-12-01
filed:
  owner: capacity-engine
  at: 2026-12-01T12:11:53Z
reported: 2026-12-01
done:
  at: 2026-12-01T12:16:56Z
  by: capacity-engine/worker
evidence:
  - type: commit
    value: 6aeebab969356c1fa25a4a8a30be1960823d68e0
    verified: 2026-12-01T12:16:56Z
  - type: test
    cmd: cd /home/omri/projects/bass-tuner && git fetch -q origin && git show
      origin/main:scripts/audit-domains.test.sh > $TMPDIR/t.sh; git grep -q 'zero live/alias
      subdomains' origin/main -- scripts/audit-domains.sh && bash scripts/audit-domains.test.sh
      >/dev/null
    exit: 0
    at: 2026-12-01T12:16:33Z
    log: evidence/bt-764b-2026-12-01T12-16-33Z-test.txt
    sha256: 9884f679f8bd6204500e575d759c130b23a5e72afc192c3a07a88ad927e1da62
    bytes: 299
  - type: note
    value: "Premise partly real: non-Vercel branch (OTHER_LIVE loop) already existed, but with all hosts
      moved, SUBS was empty and the script FATALed rc=2 before running any check. Fixed to FATAL
      only if both sets are empty; test 48 fails on parent, passes after."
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
- 2026-12-01 done by capacity-engine/worker — commit 6aeebab96935, test `cd /home/omri/projects/bass-tuner && git fetch -q origin && git show origin/main:scripts/audit-domains.test.sh > $TMPDIR/t.sh; git grep -q 'zero live/alias subdomains' origin/main -- scripts/audit-domains.sh && bash scripts/audit-domains.test.sh >/dev/null` exit 0 (log: evidence/bt-764b-2026-12-01T12-16-33Z-test.txt)
