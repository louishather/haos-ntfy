# Install, update and test

Status: written before the first install (16 Dec 2026); the app itself was tested with the ntfy binary, not on the box. Steps marked *(to check)* are expected to
work but haven't been tried on this box yet; correct them when they are.

## One-time install

1. **Token.** The fine-grained GitHub token that Vibe deploy uses (Contents: Read-only) needs
   haos-ntfy in its repository access: GitHub, Settings, Developer settings, Fine-grained tokens,
   edit the token, add the repo.
2. **Add the repository.** HA, Settings, Apps, App store, three-dot menu, Repositories, add
   `https://<github-user>:<token>@github.com/louishather/haos-ntfy`. The token is then stored by
   the Supervisor (and in backups), which is acceptable for a read-only token.
   *(to check)* If the Supervisor refuses a private repo, make the repo public instead; nothing in
   it is secret.
3. **Config repo.** Add the private `louishather/ntfy-config` repo to the Vibe deploy watch list
   (`vibe_deploy.py repos-add`), give the deploy token access to it, and deploy its `main`. It
   lands in `/share/ntfy/server.yml` (the deployer's `share/<name>` destination, which needs the updated `bootstrap/vibe_deploy.py` copied onto the box first). Without it the app runs on generic defaults (no `base-url`).
   *(to check)*
4. **Install** the ntfy app, fill in the Configuration tab (HA publish token, phone password),
   start it, and turn on Watchdog.
5. Note the app's internal hostname from its Info page, for the HA ntfy integration and the tunnel.

Both options are checked when the app starts; a bad value stops it with a message in the Log tab.

Generating values for the options (anywhere with a shell; the token format is `tk_` plus 29
lowercase letters and digits):

```sh
printf 'tk_%s\n' "$(tr -dc 'a-z0-9' </dev/urandom | head -c 29)"   # HA publish token
tr -dc 'A-Za-z0-9' </dev/urandom | head -c 24; echo                 # phone password
```

## Updating ntfy

1. Dependabot opens a PR that changes the Dockerfile's `FROM` tag (once Dependabot is set up).
2. In the same PR: bump `version` in `ntfy/config.yaml` and add a `ntfy/CHANGELOG.md` entry with a
   link to the ntfy release notes. Read the release notes for config changes and security fixes.
3. Merge. HA offers the update on the app's page (or after App store, Check for updates). Update,
   then check the app's log and send a test message.

Rollback: revert the PR (which bumps `version` again) and update, or restore the app from a
backup. HA's app backups include `/data`.

## Testing a branch

*(to check)* The app store accepts `<repo-url>#<branch>`. To test a branch: bump `version` on the
branch (for example `2.38.4-test1`), point the repository entry at `...haos-ntfy#<branch>`, update
the app, test, then point it back at main. If that doesn't work, build and run the Dockerfile
locally with `docker build` before merging, and test the rest after merge.

## Test message

From any shell that can reach the app (HA's Terminal app, on the internal hostname):

```sh
curl -H "Authorization: Bearer tk_xxxxxxxxxxxxxxxxxxxxxxxxxxxxx" \
     -H "X-Sequence-ID: test-1" -d "first" http://<internal-hostname>/alerts
curl -H "Authorization: Bearer tk_xxxxxxxxxxxxxxxxxxxxxxxxxxxxx" \
     -H "X-Sequence-ID: test-1" -d "updated" http://<internal-hostname>/alerts
```

The phone should show one notification that changes from "first" to "updated".
