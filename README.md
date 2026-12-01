# Puzzles

Sudoku, Cryptogram, Word and Nonogram, with one shared daily streak: a daily
Sudoku, Cryptogram, Word and Nonogram each day, a 30-day history and
practice play for each puzzle alongside. Auto-saving, timers that only run
while a puzzle is open, JSON backup. Installable as a PWA and as an Android
APK; all data stays on the device.

- **Web:** https://lulushu12.github.io/Puzzles/
- **Android:** [puzzles.apk](https://github.com/Lulushu12/Puzzles/releases/download/puzzles-latest/puzzles.apk), rebuilt on every push to `main`

Part of the Life Architecture app suite: it is built on
[LA-Shared](https://github.com/Lulushu12/LA-Shared) and shares its origin, so
its storage, with the other apps at `lulushu12.github.io`. It moved here from
`apps/games` (the Games app) in
[life-architecture](https://github.com/Lulushu12/life-architecture) with its
history, together with its design audit in `docs/audits/games.md`. Saved
puzzles, dailies and streaks carry over: the app still keeps them under the
`games-v1` storage key.

The chess clock that used to be part of Games now lives in the
[Chess](https://github.com/Lulushu12/Chess) app, which imports the clock
favourites saved here.

## Development

```sh
npm install
npm run dev        # http://localhost:5173/Puzzles/
npm run build
npm run apk        # debug APK via Capacitor (needs the Android SDK)
```

There is no test suite; CI checks that the web and Android builds succeed.

## Deployment

- `deploy.yml` builds and publishes to the `gh-pages` branch on every push to
  `main`, after the build check passes.
- `android.yml` builds the APK and attaches it to the `puzzles-latest` Release.
  Without the `ANDROID_KEYSTORE_*` secrets it builds a debug APK.
