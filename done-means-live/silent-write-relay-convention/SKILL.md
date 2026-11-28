---
name: silent-write-relay-convention
description: Use when writing deliverables, attachments, or cross-agent handoffs — silent-write detection, write-then-verify, and inline relay of critical content.
metadata:
  version: 0.1.0
---

# Silent-write relay convention

Silent writes are the most repeated content-loss failure class in
multi-agent systems. Three surfaces have each stranded content: worker
artifacts, profile dirs, and attachment stores (attachment registered in
the DB, bytes claimed, file never landed on disk — a DB ghost).

## Detect: every write is verified

- Write-then-verify is mandatory: after any file/attachment/deliverable
  write, read back or hash (stat size + sha256) and compare to what was
  written. A successful tool call is NOT a successful write.
- Cross-context verification: a write done in one context (container,
  scratch, chat layer) must be verified from the consumer's context, not
  the writer's.
- `touch <dir>/.probe && rm <dir>/.probe` before designing any handoff
  through a bind-mount — present-and-readable does not mean writable.
- /tmp (and scratch) deliverables evaporate with the worker container: if
  the consumer is not in the same container lifetime, the write never
  happened.

## Relay: mirror critical content inline

- Attachments are not durable storage. Any content whose loss would block
  a pipeline gets an inline duplicate: post the content itself as a task
  comment so it survives even if the file path dies.
- This inline relay has saved stranded work repeatedly; the consumer reads
  the comment instead of chasing the dead file path.
- Fail-closed rule for relayed sources: if the inline source is incomplete
  or ambiguous, the consumer says exactly which line and stops — never
  reconstruct from memory.
- For deliverables multiple workers must read, prefer a shared directory
  workspace over per-task scratch + attachment entirely — the systemic fix
  for the whole stranding class.

## Python-script handoffs (not heredocs)

- Complex inline Python through terminal heredocs fails. Write the script
  to a file in the workspace and run it.
- Content that must reach another session goes through a durable file path
  + inline comment copy, never through chat-only narration.
