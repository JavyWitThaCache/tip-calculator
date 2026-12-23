# Changelog

All notable changes to the Tip Calculator app.

## v1.4 — 2026-12-23
- Offline support: the app now stores a copy of itself on the phone
  (service worker, sw.js) and opens with no internet after the first visit.
  Updates still arrive when back online.

## v1.3 — 2026-12-23
- Added a proper home-screen icon (gold $ coin over a receipt on deep green)
  for iPhone and Android; replaces the plain letter tile.

## v1.2 — 2026-12-23
- Top-tier verdict changed from "TRRAAAAA!" to "WEPA!".
- README updated to match.

## v1.1 — 2026-12-23
- Check for updates button now checks the GitHub Pages address
  (https://javywitthacache.github.io/tip-calculator/) instead of the
  Muse share link, which prompted sign-in.

## v1.0 — 2026-12-23
- First public release on GitHub Pages.
- Bill + tip percentage inputs (optional $ and % accepted).
- Surprise verdict reveal on Enter / Calculate:
  - 20%+ : WEPA! (originally TRRAAAAA!)
  - 10-20%: Do better
  - Under 10%: If you ain't got no money take ya BROKE ASS HOME,
    and the app turns red.
- Split the check, copy a summary, add to home screen.
- Check for updates button with version check.
- Built from Javy's Python tip calculator project.
