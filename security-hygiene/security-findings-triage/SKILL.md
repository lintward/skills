---
name: security-findings-triage
description: Use when working through the open findings of a security scanner or posture tool (SAST, SCA, secrets, IaC, container or cloud scans). Classify each finding as fix, verified false positive, accepted risk, or needs-a-decision, and track fixes until a rescan proves them closed.
metadata:
  version: 0.1.0
---

# Security findings triage

Scanners produce a steady stream of findings. Left alone, the list grows
until nobody trusts it. This skill keeps the queue meaningful: at the end of
a pass, each open finding has exactly one disposition, and every disposition
has evidence behind it.

It is vendor-neutral. It works with any tool that can list findings and
mark them dismissed or ignored (for example Aikido, Snyk, Semgrep, GitHub
code scanning, Dependabot, Trivy, or a cloud provider's posture console).
Use whatever read and update interface your tool documents; nothing here
assumes a particular product.

## When to Use

- A scheduled or ad-hoc pass over a scanner's open findings.
- A new scan landed and you need to know what changed since the last pass.
- A fix has merged and you need to confirm the finding actually closed.

Do not use this to tune scanner rules globally or to change which assets are
scanned; those are owner decisions.

## Ground rules

- **Credentials stay out of transcripts.** Load scanner API credentials from
  wherever your environment keeps them (a secrets manager, an env var, a
  local file with tight permissions). Never echo, log, or paste a client id,
  secret, or token, including in error output.
- **Dismiss only with proof.** A finding may be marked false positive only
  after you have read the exact code or config it points at, or the owner has
  confirmed it. The dismissal reason must name the location and explain why
  it is not exploitable. Dismissing to improve a dashboard number is never
  acceptable.
- **Critical severity needs the owner.** Do not dismiss or accept a critical
  finding without explicit owner approval.
- **Leave asset scope alone.** Do not disconnect or deactivate a repository,
  domain, image, or account from scanning unless the owner says it is retired.
- **Fixes go through review.** Code or config changes follow your normal
  change process (review, passing CI, a clean secret scan). This skill never
  pushes changes on its own.

## Required Procedure

1. **Fetch current state.** Authenticate using the tool's documented method
   and pull the open findings with, at minimum: a stable finding or group id,
   severity, status, affected asset or file, rule or CVE, and first-seen date.
   Also pull the per-severity totals if the tool offers them.
2. **Compare with the previous pass.** Keep a small local snapshot (JSON or
   CSV) from the last run keyed by finding id. Mark each item as new,
   unchanged, severity changed, or gone. Items that vanished after a rescan
   are probably fixed; note them for step 5 rather than assuming.
3. **Classify every new or still-open item** into one bucket:
   - **Fix** - the issue is real and can be remediated. Ensure exactly one
     tracking item exists for it (per finding, or grouped per repository if
     that suits your process). The tracking item records severity, location,
     the scanner's finding id, the proposed remediation, and how to verify
     (the next scan no longer reports it).
   - **False positive (verified)** - mark it ignored or dismissed in the tool
     with a reason in the form `False positive: <path:line> - <why it is
     safe>`.
   - **Accepted risk** - keep it open. Record who owns the risk and when it
     will be reviewed again. Ask the owner before marking it ignored.
   - **Needs a decision** - do not change its status. Add it to the owner's
     decision queue together with the specific facts that would settle it.
4. **Prioritise.** Order the Fix bucket by severity, then by exposure
   (internet-facing, handles secrets or user data, reachable code path)
   before effort.
5. **Follow fixes through.** For each tracking item marked done or merged,
   check that the next scan shows the finding resolved. If it is still open
   after a fresh scan, reopen or annotate the tracking item. Never close a
   tracking item on the strength of a merge alone.
6. **Persist the pass.** Write the new snapshot and append one log line: date,
   totals by severity, counts of new, fixed, and dismissed (with reasons).
7. **Report.** Give totals by severity and the delta since the last pass,
   any new high or critical items, what was dismissed and why, and which
   tracking items were opened or verified. If nothing changed and the caller
   asked for quiet runs, say nothing.

## Verification

- Every open finding sits in exactly one bucket.
- Every dismissal names a file or config location and a concrete reason.
- No critical finding was dismissed or accepted without recorded owner
  approval.
- Each fixed item is backed by a post-fix scan result, not only a merge.
- The snapshot and log line were written for this pass.

## Pitfalls

- Bulk-dismissing a whole rule because a few hits were noise. Tune the rule
  with the owner instead, and keep triaging the rest individually.
- Treating "disappeared from the list" as "fixed" when the asset simply
  stopped being scanned. Confirm the asset is still in scope.
- Copying raw API responses into reports or tickets; they can contain tokens,
  internal hostnames, or private file paths. Summarise instead.
- Re-filing a tracking item each pass for the same finding. Match on the
  scanner's finding id first.
