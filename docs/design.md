# haos-ntfy design

Status: design agreed 16 Dec 2026, app built (trial plan step 1) and tested with the ntfy binary, not yet installed on the box. This replaces the plan that was in
haos-vibe `docs/ntfy.md` (PR 105). The Home Assistant side (the `via: ntfy` route in
`script.smart_notify`) is still planned in haos-vibe `docs/ntfy.md`, because that code lives there.

## Why

Pushover can't edit or remove a message it has sent, so a multi-stage alert (vibe deploy:
start, pull, restarting, back up) leaves several pushes. ntfy replaces or dismisses a
notification when a publish reuses its **sequence ID** (server 2.16 or later). That makes most
of the coalescing planned in haos-vibe `docs/notify-channels.md` unnecessary on an ntfy route.

## What this repo is

A private Home Assistant app repository (Home Assistant's new name for add-ons) with one app,
`ntfy`, that runs the official ntfy server image with config kept here. It reaches HAOS through
the app store, not through Vibe deploy.

Planned layout:

```
repository.yaml          app repository name and URL
ntfy/
  config.yaml            app manifest: version, arch, options schema, watchdog
  Dockerfile             FROM the official image, pinned by version
  run.sh                 reads /data/options.json, writes the secret part of the config, starts ntfy
                         (the `ha` user gets a throwaway random password hash: ntfy requires one,
                         and `ha` only ever uses its token)
  server.yml             generic non-secret defaults, used when the owner's file is missing
.github/dependabot.yml   docker updates for the Dockerfile's FROM tag
  DOCS.md                shown on the app's Documentation tab
  CHANGELOG.md           shown when an update is offered
docs/                    this file, release.md
state/                   handover notes for long work (deleted before merge)
```

## Decisions

Confirmed (16 Dec 2026):

1. **Private repo**, added to the app store as
   `https://<user>:<token>@github.com/louishather/haos-ntfy`, using the existing fine-grained
   read-only token that Vibe deploy uses (its repository access must include haos-ntfy). Forum
   reports on private app repos are mixed. If the Supervisor refuses it, make the repo public:
   nothing in it is secret (decision 3).
2. **Built on the box, no registry.** `config.yaml` has no `image` key, so the Supervisor builds
   the Dockerfile locally. The Dockerfile only adds a start script to the official image, so the
   "build" is a pull of a pinned tag. No GHCR, no registry login, no Actions minutes.
3. **Config in git, secrets in the app's options.** Amended 23 Dec 2026: the config is split from
   the app so this repo can be public. This repo's `server.yml` is a generic default. The owner's
   `server.yml` (public hostname, cache and log settings) is in the private `louishather/ntfy-config`
   repo, which Vibe deploy copies to `/share/ntfy/` (files mode, destination `share/ntfy`, added to
   the deployer for this); the app maps `/share` read-only and reads `/share/ntfy/server.yml`. The
   HA config folder (and `secrets.yaml`) is deliberately not mapped, because ntfy is reachable from
   the internet; `/share` is shared with other apps but holds no secrets. If ntfy ever needs
   something from the HA config, add that file to `ntfy-config` or deploy it to `/share/ntfy/`
   rather than mapping the config folder. `run.sh` forces deny-all, no web app, no signup, the listen address and the
   `/data` paths as environment variables (which beat the file) and refuses to start if the owner's
   file sets a key the app controls. Otherwise unchanged:
   Users, access rules and tokens are declared with ntfy's `auth-users`, `auth-access` and
   `auth-tokens`, which `run.sh` writes from the app's options at start. The secrets (the HA
   publish token, the phone user's password) are typed into the app's Configuration tab, live in
   `/data/options.json`, and are restored with HA backups. Nothing is created by hand inside the
   container, and nothing secret goes in HA's `secrets.yaml` for the app itself (the HA ntfy
   integration stores its own token in its config entry).

Proposed in the same review, no objection raised (16 Dec 2026):

4. **Message cache kept at ntfy's default 12 hours**, in a file under `/data`. The cache is what
   lets the phone catch up after being offline and what an update or delete acts on, so it is
   not shortened.
5. **Everything unused is off:** web app (`web-root: disable`), signup, attachments, web push and
   e-mail. Most of the ntfy security fixes of Dec 2026 (2.38.1 to 2.38.4) were in web push and
   e-mail.
6. **HA publishes to the app's internal hostname** (shown on the app's Info page), not the public
   one, so HA's alerts don't depend on Cloudflare. Only the phone uses `<your-ntfy-hostname>`.
7. **Fallback to Pushover.** The smart_notify route uses Pushover when the ntfy app isn't
   running (Supervisor's running sensor for the app) or the ntfy integration is unavailable, and a
   Pushover alert says when the app stops. A stopped app must never mean silent alerts.
8. **Updates by pull request.** The ntfy version is pinned in the Dockerfile, and Dependabot
   (docker ecosystem) opens a PR per release. `config.yaml`'s `version` must be bumped in the
   same PR, or HA won't offer the update. How that happens is open (see below).
9. **One topic, `alerts`, for the trial.** Per-channel topics come later, because the Android
   app's mute and priority settings are per topic.

## Security

ntfy is reachable from the internet through the Cloudflare tunnel, so:

- `auth-default-access: deny-all`. No anonymous read or write; a topic name is never the only
  protection.
- Two identities: `ha` with a token that may only write to `alerts`, and `phone` with a password
  that may only read `alerts`. No admin user is declared.
- `behind-proxy: true`, `base-url: https://<your-ntfy-hostname>`, and a Cloudflare rate limit
  rule on the hostname.
- Not behind Cloudflare Access: the phone app can't pass it (the same reason the HA companion app
  route stays public). Bot Fight Mode stays off for the zone (Alexa needs it off), so ntfy's own
  auth is the control. Min TLS stays at 1.2.
- No ports mapped to the host: HA and the tunnel both reach the app on the internal network.
- Alert text is only what smart_notify already sends to Pushover. No camera snapshots.
- Before go-live, check from mobile data that only `/alerts` (publish, and the `json`, `sse`
  and `ws` subscribe paths) and `/v1/health` answer, and that every request without credentials gets 401 or 403.
- Any change that widens what is exposed (a new topic, attachments, the web app) updates this
  section in the same PR.

## Delivery: ntfy's own connection, not Google push

From docs.ntfy.sh: the Android app doesn't use Firebase (FCM) for a self-hosted server. It keeps
its own connection ("instant delivery", one permanent notification). FCM for a self-hosted server
would need an own Firebase project and an own APK build, which isn't worth it. The author measured
the connection at about 0 to 1% battery over 17 hours.

Plan: instant delivery on the phone, battery checked for a week against the phone's baseline
(Settings, Battery usage for the ntfy app). FCM is revisited only if the cost is visible. Test the
deploy alert from a locked, idle phone before judging delivery.

## Limits, by design

- ntfy runs on the same box as HA, so when HAOS is down ntfy is too. HAOS-offline alerts stay on
  Pushover and the heartbeat Worker, and so does anything critical.
- Buttons are simpler than the companion app's: links to dashboards and the deploy alert's one
  action are all that's needed.

## Trial plan

1. **App** (this repo): Dockerfile, `run.sh`, `server.yml`, options schema, watchdog on
   `/v1/health`. Install from the app store, set the options, publish a test message from a shell
   with the `ha` token and receive it on the phone on the home network.
2. **Hostname**: add `<your-ntfy-hostname>` to the tunnel's ingress (configured locally on the box,
   not via the API), add the rate limit rule, run the security check above from mobile data.
3. **HA side** (haos-vibe): the ntfy integration pointed at the internal hostname, then the
   `via: ntfy` route in smart_notify with `tag` as `sequence_id` and the fallback from decision 7
   (tests: existing Pushover calls give the same output).
4. **First alert**: the vibe deploy alert moves over, as one notification that updates through
   start, pull, restarting and back up. Its `record_only` workaround is retired.
5. **A week side by side** with Pushover: battery, delivery while dozing, what happens when HA
   restarts. Then decide on moving more alerts via channels.

## Open questions

- Version bumps (decision 8): bump `config.yaml` by hand on each Dependabot PR, or add a small
  workflow that does it on Dependabot's branch. A workflow needs approval (CONVENTIONS "CI").
- Whether a branch can be tested before merge by pointing the app store at
  `...haos-ntfy#<branch>`, or whether main is the only thing HA can install. To check at step 1.
- Whether to keep the community ntfy app as a fallback if this one drags on.
