# ntfy

The official ntfy server, set up so Home Assistant can send notifications that update in place.
Design and security notes: `docs/design.md` in the haos-ntfy repository.

## Configuration

| Option | What to put in it |
|---|---|
| `ha_token` | Home Assistant's publish token: `tk_` followed by 29 lowercase letters or digits. It may only write to the `alerts` topic. |
| `phone_password` | The password of the `phone` user, 16 to 64 letters or digits. It may only read the `alerts` topic. |

Both are required: the app refuses to start (see the Log tab) if either is missing or malformed.
Ways to generate them are in `docs/release.md`.

## Config file

Non-secret settings (public `base-url`, cache duration, log level) come from
`/share/ntfy/server.yml`, which Vibe deploy copies from the owner's private `ntfy-config`
repo into `/share/ntfy/`. It replaces the app's generic defaults, so it must be a complete file.
The app refuses to start if it sets a key the app controls itself (auth, listen address, web app,
signup, attachments, web push, e-mail); the log lists the lines. Restart the app after a deploy
of `ntfy-config`.

## Using it

- Home Assistant publishes to the app's internal hostname (Info tab), port 80, topic `alerts`,
  with `ha_token`.
- The phone app subscribes to `https://<your-ntfy-hostname>`, topic `alerts`, user `phone`.
- Nothing is published on a host port. The web app, sign-up, attachments, web push and e-mail
  are off, and anything not explicitly allowed is denied.
- Messages are kept for 12 hours under `/data`, which is part of the app's backups.
