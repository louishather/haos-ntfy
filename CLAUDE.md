# Working in this repo

A private Home Assistant app repository (apps were formerly add-ons) with one app, `ntfy`: the
official ntfy server image plus config, so HA can send notifications that update in place. Why
and how it is built: `docs/design.md`. Install, update and test steps: `docs/release.md` (read
it before changing `ntfy/config.yaml`, the Dockerfile or anything about releases).

This repo reaches HAOS through the app store (Supervisor), **not** Vibe deploy. Whatever is on
`main` with a new `version` in `ntfy/config.yaml` is offered as an update in HA, so `main` is
what's live here too.

Shared rules for every repo are in haos-vibe `CONVENTIONS.md`. Don't read it whole: list its
headings and read the section the task needs. For this repo that is usually "Working pattern",
"Branches and deploys", "Secrets", "CI (GitHub Actions)" and "Models and effort". Packages,
dashboards, Zigbee and naming of entities don't apply here: the HA side of ntfy lives in haos-vibe.

## Rules

- **No secrets in git, ever.** Tokens and passwords are app options (Configuration tab, stored in
  `/data/options.json`). `ntfy/server.yml` holds only generic non-secret defaults (no hostname, no
  names); the owner's own `server.yml` lives in the separate private `ntfy-config` repo and is
  read from `/share/ntfy/server.yml`. `run.sh` adds the `auth-users`, `auth-access` and
  `auth-tokens` entries from the options at start. Example values
  in docs are obviously fake (`tk_xxxxxxxx...`).
- **This repo is meant to go public.** New text and code here must not contain the owner's
  hostname, names, e-mail or tokens: those belong in `ntfy-config` or the app's options.
- **Deny by default.** `auth-default-access: deny-all` stays. Web app, signup, attachments, web
  push and e-mail stay off. A change that exposes anything new (topic, feature, port) needs the
  Security section of `docs/design.md` updated in the same PR, and saying so in the PR.
- **Pin the ntfy version.** The Dockerfile's `FROM` uses an exact tag, never `latest`. A version
  change also bumps `version` in `ntfy/config.yaml` and adds a `ntfy/CHANGELOG.md` entry, or HA
  won't offer the update.
- **amd64 only** (the HAOS host). Don't add architectures unasked.
- **No host ports.** HA and the Cloudflare tunnel reach the app on the internal network.
- Persistent files (message cache, user database) go under `/data`, so they survive restarts and
  are in HA backups.
- Keep the image thin: the official image plus the start script. Anything heavier (a build step,
  a registry, a second process) is a design change: ask first.
- Branches: `feat/<YYYY-MM-DD>-<thing>`, `fix/...`, or `docs/...` for writing only, date opened.
  Work on a branch, PR to main, squash-merge.
- Long work keeps `state/<branch-name>.md` (slashes as `-`), short, committed after each
  milestone, deleted in the last commit before merge. Never a root `state.md`.
- No CI yet. Adding a workflow needs asking first (CONVENTIONS "CI").
- When suggesting next steps, name the model and effort for each (CONVENTIONS "Models and effort").

## Context

- HA uses the built-in ntfy integration (`ntfy.publish` with `sequence_id`, `ntfy.clear`,
  `ntfy.delete`), pointed at the app's internal hostname. `script.smart_notify` in haos-vibe maps
  an alert's `tag` to `sequence_id`. Pushover stays the default route and the fallback.
- The phone reaches the server at `https://<your-ntfy-hostname>` through the existing tunnel
  (ingress configured locally on the box). The real hostname is in the owner's private `ntfy-config` repo, never here. Not behind Cloudflare Access: the phone app can't pass it.
- When HAOS is down, ntfy is down too. HAOS-offline and critical alerts stay on Pushover.
