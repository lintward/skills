# Lintward — Free Agent Skills Pack

A free, generic pack of 14 agent skills for security hygiene, verification
discipline, and host/network auditing. Designed for any agent harness
(Claude Code, Codex, Cursor, Hermes, OpenClaw, or similar).

This repository is the source of truth for the free pack listed at
[lintward.dev](https://lintward.dev). The site rebuilds from this repo, and
each skill's full text is published there as well.

## The three groups

### 1. security-hygiene/

Skills for avoiding common security mistakes: injection hygiene, audit
workflows, credential handling, root-cause analysis, and scanner
findings triage.

| Skill | What it covers |
|---|---|
| **python-injection-hygiene** | argv, not splice; stop `python3 -c` injection |
| **security-audit-workflow** | read-only audits with live evidence |
| **credential-handoff** | secrets through chat without exposure |
| **host-credential-types** | token-type traps and paste discipline |
| **repeat-finding-root-cause** | stop patching symptoms, fix causes |
| **security-findings-triage** | classify scanner findings; prove fixes by rescan |

### 2. done-means-live/

Verification discipline: prove the work landed, not just that it was
attempted.

| Skill | What it covers |
|---|---|
| **done-means-live** | evidence by task type; sandbox files never count |
| **silent-write-relay-convention** | write-then-verify; mirror critical content |
| **artifact-byte-delivery** | sha-gate every hop between agent seats |
| **completion-receipts** | deliver bytes, not paths; host evidence only |
| **qa-signoff** | 4-point checklist and verdict format |
| **task-pass-fail-check** | compact PASS/FAIL check against acceptance criteria |

### 3. host/

Read-only host and network diagnostics using sysfs and standard tools.

| Skill | What it covers |
|---|---|
| **host-hardware-triage** | PCI/USB/disk diagnostics via sysfs |
| **network-audit** | read-only LAN auditing on networks you own |

## Installation

Copy each **inner** skill folder (e.g. `security-hygiene/python-injection-hygiene/`,
`done-means-live/done-means-live/`, `host/network-audit/`) into your agent's
skills directory. Do **not** copy the repo root or the group folders — many
harnesses only scan one level deep.

- **Claude Code**: `~/.claude/skills/`
- **Codex**: `~/.codex/skills/`
- **Cursor**: `.cursor/skills/` (project) or `~/.cursor/skills/` (user)
- **Hermes**: `~/.hermes/skills/` or the active profile's skills dir
- **OpenClaw**: `~/.openclaw/skills/`

Each skill is a folder with a `SKILL.md` file. The agent reads the
frontmatter `description` to decide when to load it.

A machine-readable index of the pack lives in
[skills-manifest.yaml](skills-manifest.yaml).

## Read every skill before installing

Skills are code-adjacent: they influence how the agent behaves, what
commands it runs, and what it trusts. Read each `SKILL.md` and decide
whether its rules match your security model. A skill that is wrong for
your environment is a liability, not an asset.

## License

MIT — see [LICENSE](LICENSE).

## Reporting issues

See [SECURITY.md](SECURITY.md).
