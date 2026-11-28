---
name: credential-handoff
description: Use when handoff scripts touch credentials or secrets. Structure-only checks, delivery discipline, and rotation rules.
metadata:
  version: 0.1.0
---

# Credential handoff through chat

## When to Use

- Any block destined for the user's terminal that reads, writes, or stores
  credentials, tokens, API keys, or secret env files.
- Any diagnosis of repeated credential/auth failures across a chat handoff.

## Always-on rules

- **ASK when a premise is unverified before building anything on it.**
  Confirm account identity, 2FA status, sender/recipient roles, and which
  system owns the credential BEFORE writing the first command. Five rounds
  of auth failures come from one unasked question ("which account are we
  sending from?").
- **Never hand-place redaction markers (`***`) inside code blocks.** The
  literal env-var name is not a secret — only values are. Hand-placed
  markers break the code.
- **No secret value may transit chat.** If one appears, note it as burned
  and rotate after the task succeeds — proceed first, rotate after, never
  treat an exposed value as clean.
- **Deliver as script files, not one-liners**, whenever logic touches
  secret-bearing files, `$()` substitution, or multi-step flow — and when
  the script READS a stored credential, prefer running it from disk on a
  shared `rw` mount over a pasted heredoc, so nothing transits chat at all
  (see the delivery section). One-liners get corrupted in transit, and a
  heredoc is still text crossing the same channel.

## Procedure: write the handoff block

1. Wrap logic in a single `cat > /tmp/<name>.py <<'EOF' ... EOF` +
   `python3 /tmp/<name>.py && rm /tmp/<name>.py` unit. State explicitly
   that the WHOLE block must be copied — a partial copy of a heredoc block
   silently does nothing (missing `cat` line = file never created = 'No such
   file' or a stale script runs).
2. **Mangle-proof the strings.** The chat layer's secret-redaction rewrites
   literals that LOOK like secret assignments — env-var-name-adjacent-to-
   quote sequences and `$( ... )` command substitution — producing
   SyntaxError on the user's terminal. Defuse by construction:
   - Build assignment keys so the pattern never appears:
     `key = "SMTP_" + "PASSWORD" + chr(61)`
   - Values: never embed; read them from the file or capture from user
     input at runtime.
   - Shell command substitution: avoid entirely inside handoff blocks —
     do the work in Python.
3. **Make input visible by default.** Use `input()`, not `getpass` —
   invisible input causes repeated failed pastes (user cannot see paste
   errors, whitespace, or truncation). Print masked fingerprints for
   verification: `print(f"starts: {p[:4]}... ends: ...{p[-4:]}")` so the
   user can eyeball against the source page.
4. **Normalize input defensively:** strip whitespace (some providers display
   passwords as `xxxx xxxx xxxx xxxx` — 19 pasted chars is 16 real ones),
   validate length, warn (don't abort) on mismatch.
5. **Rewrite, don't append** to secret env files: filter out existing lines
   with the same key, then write one clean line. Appended duplicates
   silently shadow each other and poison later reads.
6. End the block with a self-verifying printout (key name + value length
   per line) so file state is confirmed in the same paste.

## Procedure: diagnose repeated auth failure

0. **Never build a diagnosis on numbers measured through chat.** Any length
   or shape figure that came back from a pasted command is a measurement of
   the MANGLED string, and a mangled credential is indistinguishable from a
   malformed one from the outside. Get the measurement from a script
   EXECUTED FROM DISK on the host.
0b. **Always run a control: the identical request with a deliberately
   bogus credential.** Cheapest decisive test there is. If the real
   credential returns the same status AND the same response body as a
   fabricated one, the credential is the problem — full stop; no theory
   about scopes, headers, or the relay survives it.
0c. **Compute every EXPECTED value in the probe from the same inputs the
   check uses; never type it into the printed string.** A hardcoded
   expectation that contradicts the probe's own arithmetic prints a
   mismatch that is entirely self-inflicted.
1. Confirm the file holds exactly one clean key line, and fingerprint the
   value with length plus a sha256 identity prefix (never content — the
   identity lets a later run confirm a re-paste actually changed the file).
2. Test the credential against the cheapest independent protocol (e.g.
   IMAP login to validate an SMTP app password) — one decisive test
   separates bad-value / wrong-account / service-side, where send retries
   change nothing.
3. If invalid: check account scoping first (which account's security page
   issued it — verify the signed-in avatar), then the per-account 2FA
   prerequisite, then provider propagation delay (wait once, retry once).
4. If valid independently but failing on the target: suspect propagation,
   not the credential — wait and retry once.

## Rotation and exposure

- Reference a live credential by fingerprint only (first 4 + last 4) in
  tickets and chat.
- Rotation is the fix for exposure, not caution: continue the task with the
  burned value, rotate after success, move storage to the vault once one
  exists so chat never touches values again.
- If output shows `***` where real text should be, suspect the chat
  redaction layer, not the user — but do NOT try to defeat it by
  re-pasting or by splitting the literal across variables. The masker keys
  on the header/assignment SHAPE, so a fragmented phrase still gets caught
  and each attempt burns a round-trip. Move execution off chat instead
  (delivery section below), and never treat a re-paste as a fix.

## Delivery: run it from disk, not through chat

- When a diagnostic must touch a real credential, write the script to a
  mount that is BOTH shared with the host and `rw`, then hand the user a
  single `python3 <path>` line. This beats the heredoc-paste block
  outright for secret work: nothing transits chat, so there is nothing for
  the redaction layer to mangle, nothing for a partial copy to drop, and
  the bytes the script reads are the real ones.
- Probe for that mount before assuming you must paste:
  `mount | grep -E 'rw,'` and keep only paths that are genuinely
  host-visible — a workspace subvolume bound `ro` will not work. Say the
  exact path so the command is copy-pasteable as one line.
- Keep the probe's OUTPUT structure-only: lengths, character classes,
  stray-character (index, codepoint) pairs, separator segment lengths, and
  a sha256 identity prefix. Positions and codepoints are enough to
  diagnose; the characters themselves never leave the file.
- Verify the script ON DISK before handing it over — `py_compile`, plus a
  grep for stray asterisk runs and for the literal credential-shaped
  phrase. A file written through a masked channel can arrive corrupted
  exactly where it matters, and `bash -n`/`py_compile` will not flag
  semantic quoting damage inside a nested shell string; prefer parsing
  `env` output over interpolating a variable name into one.

## Structure-only credential check (prose)

When a script checks a stored credential, it reports structure only:
length, expected-length match, literal prefix match, payload character
classes, stray-character positions and codepoints, CR/LF/space/TAB
presence, separator segment lengths, and a sha256 identity prefix. The
script prints a CLEAN/SUSPECT verdict and NEVER prints the value. Positions
and codepoints are enough to diagnose; the characters themselves never
leave the file.

## Pitfalls

- A value that reads as the right LENGTH can still be invalid: a stray CRLF,
  a trailing space, or a second credential glued on with a separator all
  survive the length check and fail auth. Shape, not length, is what
  separates a truncated paste from an unrecognized key.
- Account scoping is per-account: app-password-class credentials issued
  while signed into account A never authenticate account B, no matter how
  similar the names. Verify the issuing account before generating.
- Credential-bearing flows still follow the standard gate chain (implementer
  → coordinator → security reviewer → user); this skill covers handoff
  mechanics only.
