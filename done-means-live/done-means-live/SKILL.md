---
name: done-means-live
description: Use on every task completion for build/ci/deploy/ops/review. Done means host-visible evidence, never sandbox files or self-review.
metadata:
  version: 0.1.0
---

# Done means live

## Rule

Task completion is a claim that the world changed in the way the task
promised. A file in the worker sandbox, a self-review, or a path the next
agent cannot read is not done.

## Evidence by task type (must appear in summary + metadata)

| type | live evidence (at least one) | never counts |
|---|---|---|
| spec | acceptance list + paper package sha256 + next review card id | "looks good" |
| build/ci | PR URL + CI green + test_cmd tail; or host path + host sha | /tmp, scratch-only, self-hash |
| review | verdict APPROVE/REJECT/CHANGES + files reviewed + hashes | comment-only GO |
| qa | checklist 4/4 with evidence lines | rubber stamp |
| research | memo path on shared storage + >=3 sources | chat-only |
| deploy/ops | run number + VERIFY line from host + service/timer/file read-back | dry-run as apply |
| merge | merged PR url | open PR |

## Hard refuses (worker must block, not complete)

- Claiming a service is up without a listen/read-back from the host context.
- Claiming a timer without `is-enabled`/`list-timers` evidence.
- Claiming files delivered when they exist only under the task scratch or
  /tmp.
- Self-review as the only review on a deliverables task.
- Completing a built run package without a linked review card (file it in
  the same run).
- Completing review APPROVE on a package without filing a ready-for-owner
  child in the same run.

## Scratch

Use the task workspace only. Never write deliverables to a shared /tmp or
any path another task reuses.

## Complements

Does not replace completion-receipts or other verification skills. Where they
conflict, the stricter live-evidence rule wins.
