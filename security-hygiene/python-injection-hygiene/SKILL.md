---
name: python-injection-hygiene
description: Use when bash runs python3 -c with vars; argv, not splice. Stops quote-context injection in pre-auth code paths.
metadata:
  version: 0.1.0
---

# Python injection hygiene in bash orchestrators

Rule: **never splice variable content into `python3 -c` source strings.** A
value containing `"` or `;` breaks the quote context and gains arbitrary code
execution — even if the code path is a pre-auth *parser* (real cases:
attacker payload fired before any auth gate; canary PoCs confirmed).

## The fix pattern

- Pass values as **argv**: `python3 - '<static snippet>' "$VAR"` with
  `sys.argv[1]` in the snippet.
- Data via heredoc-fed stdin only if trusted-but-large; untrusted values
  go argv, never string-spliced.
- Script itself as heredoc-literal (`<<'PYEOF'`) — no bash expansion
  inside the code.
- Interpolating a *trusted-owner-owned* field name is lower risk but still
  splice-shaped — prefer argv there too.

## Companion hardening (same family)

- Capture regexes must not span lines: `[^ |\n]+` not `[^ |]+`.
- Re-verify file sha immediately before exec (TOCTOU close), abort on
  change.
- Deny-scan patterns are best-effort, never a boundary — document as
  such. Add eval/base64/perl -e/python -c/os.system/__import__/subprocess/
  exec( alongside sudo/install/firewall terms.
- Verify a fix by replaying the actual attacker payload against the fixed
  binary and checking the side-effect (canary) did NOT occur — parsing deny
  output is not proof.

## Why argv works

Shell passes `$VAR` as one process argument; python reads it as data via
sys.argv. No quote context to escape, no snippet eval — the injection
surface is gone structurally, so regex hardening alone is insufficient.
