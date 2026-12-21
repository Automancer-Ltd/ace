# ace

The one-page site of client Ace Credit (accident claims, taxi hire), live at https://acecredit.co.uk.

## Production

- Merging to `main` publishes the live site: GitHub Pages serves it straight from the branch. There is no staging.
- Pages publishes repo files unless `_config.yml` excludes them (dot folders are left out anyway). Add any new
  repo-only file or folder there.

## Commands

- `scripts/check` is the one check and what CI runs, at 1280 px and 320 px. It downloads Chromium.
- `scripts/verify-live` after a merge: it waits for Pages to serve the merged commit, then checks the live page.
- `git config core.hooksPath .githooks` turns on the secret-scan hooks in a fresh clone.
- Uptime: `obs uptime ace`. There is no error reporting; the page runs no application code of its own.

Roll back with a revert through a pull request, then `scripts/verify-live`. Do not force-push or reset `main`.
