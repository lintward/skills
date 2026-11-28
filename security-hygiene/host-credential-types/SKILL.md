---
name: host-credential-types
description: Use when configuring host creds or pasting secrets. Token-type traps, env-file conventions, and paste discipline.
metadata:
  version: 0.1.0
---

# Host credential types — common traps

## When to Use

- Configuring third-party API access, backup tooling, or cloud service
  credentials on a host.
- Handling paste blocks or chat output that contains secrets.

## Third-party API keys for ops work

- Keys reach agents ONLY via the credential lane (host-only env file like
  `<HOME>/env/<service>.sh`, chmod 600) — never ask for or paste a key in
  chat, never hardcode one in a task body.
- API-wrapper tools from marketplaces read the key from an env var — set
  it from the env file in the same command line; a missing key fails every
  subcommand with an auth error, not a helpful "key unset" message.

## Cloudflare Workers secrets: a Worker secret is NOT an API token

- `wrangler secret put <NAME>` prompts for a VALUE, not a token — for
  a generic `WEBHOOK_TOKEN` (or similar) that is a self-invented random string
  (`node -e 'console.log(require("crypto").randomBytes(24).toString("base64url"))'`);
  the Cloudflare API token goes in the `CLOUDFLARE_API_TOKEN` env var (or
  `wrangler login`), never at a secret prompt. Creating secrets before
  first deploy is fine — wrangler offers to create a placeholder Worker
  (answer Y); the script lands on `wrangler deploy`.
- The deploy API token uses the **Edit Cloudflare Workers template**
  constrained to the specific zone (Include → Specific zone) — no global
  account token.
- **A Worker relay 502 with `Invalid URL` on its stored secret means the
  secret VALUE is malformed (truncated/mangled paste), not a Worker bug.**
  Re-run `wrangler secret put <NAME>` and paste the value fresh from its
  source; the Worker refusing to post to a mangled URL is validation
  working.
- Discord webhook URLs are secrets (anyone holding one can post to the
  channel). Copy fresh from channel Integrations; a half-pasted URL stored
  as a secret fails only at relay time, not at `secret put` time.

## wrangler via npx

- Wrangler is a project-local devDependency — invoke as
  `npx wrangler <cmd>`, never bare `wrangler`; bare invocation fails
  command-not-found even when npx works.
- npm install over files extracted by a DIFFERENT user/container loses the
  execute bit on postinstall binaries (esbuild `bin/esbuild`): `EACCES
  spawnSync .../bin/esbuild`. Fix in place:
  `chmod +x node_modules/esbuild/bin/esbuild && npm install`; reinstall
  (`rm -rf node_modules && npm install --foreground-scripts --unsafe-perm`)
  if re-extraction re-breaks it.

## Shopify Admin API: token types are NOT interchangeable

- Admin API **access token** = `shpat_…` (what API calls need).
- `shpca_…` / `shpss_…` = API key/secret pair (OAuth / app provisioning),
  NOT a valid bearer Admin token.
- Symptom when wrong type installed: persistent `401 Invalid API key or
  access token` even though the file is well-formed.
- Rotating the *secret* in the admin dashboard does NOT refresh the token —
  must reveal/rotate the token and (after scope changes) **reinstall the
  app**.
- Cred file convention: host-only `<HOME>/env/shopify.sh`, chmod 600.
  Storefront password (for browser automation against the password-gated
  store) goes in the same file as a separate var — never in chat.

## BORG_PASSCOMMAND takes a COMMAND, not a password

- `BORG_PASSCOMMAND='cat /path/to/keyfile'` — borg *executes* the string.
  A raw password string → `Passcommand supplied in BORG_PASSCOMMAND
  failed: [Errno 2] No such file or directory` (borg tried to exec it).
- Both BORG_PASSPHRASE and BORG_PASSCOMMAND unset → `Cannot acquire a
  passphrase` exit 2.
- Sandboxed agents cannot read borg repos (no passcommand in runner env) —
  repo freshness checks are host-lane only.

## Paste discipline

- Never inline passwords in paste blocks to agents; reference a keyfile
  path instead.
- Placeholder check before rotating: if a pasted "password" reads as
  invented filler, confirm with the user whether it was a placeholder
  before treating the credential as exposed.
