---
name: artifact-byte-delivery
description: Ship file bytes between agent seats; sha-gate every hop. Declared contract, verified landing, escalation ladder.
metadata:
  version: 0.1.0
---

# Artifact byte delivery between agent seats

Class: moving a deliverable file (script, config, report) from one agent's
sandbox to a task card so another seat or human can consume it. Every hop
is untrusted until sha-verified.

## Always-on rules

1. **Canonical bytes live in a durable artifacts path**
   (`<HOME>/artifacts/<agent>/<date>/<task>/`), never /tmp — tmp staging
   vanishes between kernel resets. Re-derive base64 from the durable path
   on every attempt.
2. **Declare the contract first:** before attaching, record filename +
   exact byte size + sha256 in the task comment that accompanies delivery.
   A delivery without a declared sha is unverifiable by definition.
3. **Verify the landing before claiming delivery:** after the attach tool
   returns ok, call the attachments-list tool and check the reported size
   equals the declared byte count AND the stored path hashes to the declared
   sha when reachable. A returned `ok` is not a delivered artifact.
4. **Never hand-copy base64 across turns or tool calls.** Truncation of
   long payloads in transit is the recurring failure mode; a stored size
   shorter than declared is the tell. If a hand-copied payload lands short,
   treat it as junk and re-deliver via a fresh derivation, not a patch.
5. **A truncated/sha-mismatched attachment is junk, flagged immediately:**
   post a do-not-review comment on the task naming the attachment id,
   stored-vs-declared size, and the correct sha. Never leave a corrupt
   artifact unflagged — a reviewer diffing against it poisons the whole
   review.
6. **Cross-seat visibility is not guaranteed:** the stored attachment path
   may be unreadable from your sandbox. When it is, the size field on the
   attachments list is the strongest sandbox-side check; the authoritative
   receipt is a host-side `sha256sum` run by a seat that can read the file.
7. **Chunk large payloads only as a transport fallback:** prefer a single
   verified encode-attach cycle; if chunking is forced, write chunks to
   individual files and reassemble+sha-verify before attaching.

## Verification loop (per attempt)

```
sha256sum <durable path>          # derive expected
<encode>                          # base64 of the exact bytes
<attach call>                     # with declared content_type + filename
<attachments-list>                # confirm size == declared
```

Mismatch at any step → rule 5, then retry from step 2 of a fresh encode.
Fail once with the exact remediation; never retry-loop on the same
delivery path.

## Escalation ladder when agent-side attach keeps truncating

1. First two agent-side attempts land short → stop re-encoding from the
   same path in the same seat; the encode/relay path itself is suspect.
2. Escalate to the host-CLI attach lane: an orchestrator/host session can
   run the attach CLI directly against the durable artifacts path — no
   base64 relay through the agent context at all, which removes the
   truncation mechanism entirely.
3. When the orchestrator's delivery lands, re-attach isn't needed — verify
   the new attachment id + size readback on the receiving seat, post the
   delivery-confirmation comment naming that id (discarding the junk
   attachments by id), and point the review at the new target.
4. Before any review starts, the receiving seat re-verifies INDEPENDENTLY:
   sha the durable canonical path on its own seat, re-run the test suite
   against bytes staged under the filename the harness expects, and only
   then confirm the attach size readback matches. A prior session's green
   result is not this session's evidence — bytes and paths can change
   between turns; re-derive, don't cite.
5. A runbook that greps by a FIXED filename needs that exact filename
   present: when staging a review, place the artifact under the name the
   harness/referencing task expects (a versioned `file-v1.2.0.sh` does not
   satisfy a harness looking for `run.sh`) — copy first, then run.

## Pitfalls

- Attachment stores may rename on collision (`file (1).ext`,
  `file (2).ext`); match by attachment id and sha, not filename. A third
  attempt with the same filename produces a second rename — expect it,
  don't chase it.
- Newline/whitespace handling in attach layers can shift byte counts by a
  few bytes even when content survives — only the sha settles it, which is
  why rule 3 exists and rule 6 names the fallback.
- A size readback within a few bytes of declared is NOT 'close enough' —
  a size mismatch means unverified content even if it looks benign;
  escalate to the host-CLI lane or host-side sha rather than arguing the
  delta is cosmetic.
- When the SAME canonical file exists in two seats' artifacts dirs, stage
  the review copy under the consuming harness's expected filename BEFORE
  running the suite, and re-verify sha after the copy — a copy step is
  itself a mutation point. Then treat the harness's PASS/FAIL as fresh
  evidence of the delivered bytes, not of the original artifact.
- A review task under a LIVE worker claim refuses completion even by the
  authoring seat — the verdict comment on the task is the review record;
  do not force-close a run you don't own.
