---
name: completion-receipts
description: Receipts rule for task deliverables + host-only evidence. Deliver bytes not paths; verify from a different context.
metadata:
  version: 0.1.0
---

# Completion receipts rule

1. **Deliver bytes, not paths.** Every task whose body demands deliverables
   must attach the bytes on-card and/or paste full content as a comment
   BEFORE completion. A path, a claim, or a sha256 computed inside the
   writing container never counts.
2. **Host evidence only.** File-existence and hash proofs count only when
   produced on the host (user-run command, hash-pinned-at-run-time paste,
   or another agent with host-visible evidence). A container-side "file not
   found" or divergent hash is a DESYNC SIGNAL, not proof of absence or
   corruption.
3. **Reviewer checklist:** attachments present? byte sizes match claims?
   hash recomputed on host? No on-card bytes on a deliverables task →
   reject without reading the summary.
4. **Verify from a different context than you write.** Never self-report a
   verification your own sandbox produced.
5. **Hash-pin at RUN time:** any paste gate must print and verify expected
   sha256s on host mid-run and abort on mismatch.
6. **Inherit nothing from a dead or reaped run.** A run that dies mid-task
   or is reaped as a protocol violation has produced claims, not receipts:
   the successor re-derives and re-hashes its evidence from scratch, and
   you re-hash any figure before repeating it to the user. A prior run's
   summary or file list is the phantom-path vector — it enters the record
   the moment it's believed instead of checked (extends rule 4 across
   runs).
7. **Host apply is the log, not the chat tail.** Close ops only when the
   host log contains a real `VERIFY: PASS`/`FAIL` result line (not a
   comment that mentions the phrase). Chat `== DONE <name>.` without that
   line is an incomplete paste — serve
   `grep -n 'VERIFY:' <logdir>/<package>-*.log` and wait. Do not treat a
   glob hit on an older sibling package's log as this run.
