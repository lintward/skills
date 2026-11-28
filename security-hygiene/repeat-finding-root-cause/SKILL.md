---
name: repeat-finding-root-cause
description: Use when a review CHANGES item (or any failure) matches one already seen on a prior round. Stop patching the symptom; fix the cause.
metadata:
  version: 0.1.0
---

# Repeat-finding root-cause

When a review CHANGES item (or any failure) matches one already seen on a
prior round of the same chain, or the same class across tasks, STOP patching
the symptom.

## When to Use

- A review returns CHANGES (or similar failure) on the same symptom class as
  a prior round of this task or related tasks.
- You see the same error pattern (e.g. missing .env.example, escape drift in
  generated scripts, permission issues on outbox files) re-appearing after
  "fix".

Do not use for first-time issues or unrelated tasks.

## Required Procedure (do not skip)

1. List prior occurrences: search task comments, grep for the CHANGES item
   ID or symptom class. Record the prior task IDs.
2. State a root-cause hypothesis in the task comment or body: "root cause: X
   (e.g. dotfile stripped by a sweeper; JSON escaping in python -c heredoc;
   outbox file not owned by the right user 0644)".
3. Test the hypothesis:
   - Watch the file/folder for 10+ min if transient.
   - Check for sweepers, cron jobs, ACLs, installers, .gitignore rules.
   - Use terminal to ls -la, stat, inotifywait if available, or simulate
     the generation step.
   - Verify against known causes list.
4. Fix the CAUSE or route around it structurally:
   - Example: rename to no-dot filename (e.g. env.example) + update
     installer to rename/copy at apply time.
   - Use heredocs for bash generation instead of python -c with escaped
     quotes.
   - Ensure outbox files: owned by the right user, 0644, single link,
     world-readable.
5. Post a persistence receipt: append the root cause + task IDs + fix to a
   lessons-learned file under a dated heading. Include the test evidence.
6. Update the task comment with the list, hypothesis, test results, and
   link to the lessons entry. Then request review or complete only after.

## Known Causes (seed list; extend on discovery)

- Dot-env files stripped in shared workspaces (use non-dot names + installer
  rename).
- python3 -c / JSON escape drift producing literal \" in generated bash
  (always write bash with heredocs or cat <<'EOF').
- Outbox files must be owned by the right user, single link, world-readable
  (0644); never root or 0600.
- (add more as found; always test before assuming)

## Verification

- Prior task IDs listed explicitly.
- Root cause hypothesis stated and tested (not just "fixed the symptom
  again").
- Structural change (not re-creating the file).
- Receipt in lessons-learned file with sha or link.
- Task comment has the full trail.

## Pitfalls

- Do not just re-apply the symptom fix from last round.
- Do not guess; use terminal to inspect live state.
- If the cause is in another component's install or shared code, file a
  cross-component task.
