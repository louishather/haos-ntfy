# Changelog

## 2.38.4-2

- Config split: the owner's non-secret `server.yml` (public hostname, cache and log settings) now
  comes from `/share/ntfy/server.yml`, deployed from a separate private repo. Without it
  the app uses generic defaults, which have no `base-url`.
- Settings that keep the server closed (deny-all, no web app, no signup, listen address, `/data`
  paths) are forced by `run.sh` as environment variables. An owner file that sets any key the app
  controls makes the app refuse to start, with the lines listed in the log.
- The ntfy version is unchanged (2.38.4).

## 2.38.4

- First version of the app: official ntfy 2.38.4 image, non-secret config from `server.yml`,
  users, access and token from the app's options.
- Release notes: https://github.com/binwiederhier/ntfy/releases/tag/v2.38.4
