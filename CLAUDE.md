# Notes for Claude

## The app

Sudoku, Cryptogram, Word and Nonogram, with one shared daily streak across
the four. Formerly "Games" in life-architecture; its chess clock moved into
the Chess app. Web at `/Puzzles/`, APK on the `puzzles-latest` Release.

## Names that deliberately stay "games"

- **Storage:** `games-v1` (the store), `games:view`, `games:lastBackup`, and
  the backup prefix (so backups are named `games-backup-DATE.json`). Renaming
  any of them loses the user's progress or their "Last backup" date.
- **Legacy keys in the store:** `chess`, `chessPrefs`, `settings.tenthsSec`
  and `stats.chess` belong to the old clock. The store must pass them (and any
  other unknown key) through untouched on every save and restore, because the
  Chess app reads `games-v1.chessPrefs` once to import the user's favourites.
- **Event ledger:** app id `games` and event type `games.solved`. Life
  Architecture reads them to complete quests.
- **Android:** `applicationId`/`appId` `io.github.lulushu12.games`. Changing it
  makes a different app on the phone.

## Checks before pushing

There is no test suite. CI checks `npm run build` and
`npx vite build --mode android`. For behaviour changes, run
`npx vite preview` and drive each puzzle with Playwright; after any store
change, confirm the legacy keys above survive a save and a backup round trip.
## Part of a suite

This app is one of several personal apps that used to live together in
`Lulushu12/life-architecture` (LA) and now each have their own repo:
Chess, Ortho, Whist, Puzzles and Food, plus LA itself (Life Architecture,
Breathe, Focus). They share:

- **LA-Shared** (`Lulushu12/LA-Shared`): UI, store, backup panel, event
  ledger and the service-worker Vite plugin, installed from a git tag
  (`"@lulushu12/la-shared": "github:Lulushu12/LA-Shared#vX.Y.Z"` in
  `package.json`) and aliased as `@shared`. Change shared code in LA-Shared,
  tag a new version there, then bump the tag here; don't copy shared code in.
- **One origin**, `lulushu12.github.io`, so localStorage and CacheStorage are
  shared by every app. Never clear caches by a name prefix you don't own, and
  never assume a storage key is private to this app.
- **Cross-repo changes** (LA-Shared bumps, signing keys, moving apps) are
  coordinated from one place rather than from each app's thread. If a task
  needs another repo, say so instead of reaching into it.

## Working here (Claude Code cloud sessions)

- The network proxy blocks `*.github.io`, so the live site can't be loaded
  from here. Check a deploy with
  `gh api "repos/Lulushu12/<repo>/deployments?environment=github-pages&per_page=1"`
  and its `/statuses`.
- These are refused from here and need the user: creating tags, deleting
  branches, changing repo settings (Pages, visibility, default branch),
  reading or setting Actions secrets, the Pages API.
- Chromium is pre-installed at `/opt/pw-browsers/chromium`. If the pinned
  `@playwright/test` can't find its browser, copy `playwright.config.js` to a
  temporary config outside the repo with
  `launchOptions: { executablePath: "/opt/pw-browsers/chromium" }`. Never run
  `playwright install`. Plain `require('playwright')` scripts work as is.
- `vite build --mode android` overwrites `dist/` without a service worker;
  rebuild for the web before serving `dist/` to test offline behaviour.

## Android

Capacitor wraps the same web build. `android.yml` builds the APK on every
push to `main` and attaches it to the `<app>-latest` Release (a fixed URL).
The version comes from the workflow run number. Builds are signed with the
suite's one release key when the four `ANDROID_KEYSTORE_*` repository
secrets are set, otherwise with a throwaway debug key (and then an update
can't install over the previous APK: the user has to back up, uninstall,
reinstall and restore).
