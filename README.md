# Got Five! — local version

Unofficial web version of the deduction game **Got Five!**, playable **offline**, for **2–4 players on a single device**, or **solo 1v1 against a local AI**.

## Play online

**<https://elarif.github.io/stunning-octo-fortnight/>**

The site is published with GitHub Pages through GitHub Actions on every push to `main`. The workflow injects the short commit SHA into `js/version.js` and displays it at the bottom of every screen. Double-click the commit hash, or tap it on a touch device, to check for and download the latest deployed version. The site is installable as a PWA and works offline after the first load.

The app acts as the neighbor who answers clues. Players pass the device around; everyone else looks away. **GOT FIVE!** can only be called during the active player's turn.

The turn screen uses the home 3D theme: the deduction sheet first, then the public tiles on the left and the hand on the right on desktop (stacked on mobile), with GOT FIVE inside the hand panel. The public-tile panel explains the `+` reveal and the tile choice; the sheet carries the manual-cross hint and separates automatic from manual marks, with a button to clear all manual crosses. The next target is animated with a yellow ring: the `+` bounces during a reveal, the public tiles shake one after another when one must be chosen, and the hand cards bob in sequence during a comparison; under reduced-motion the ring stays static. The sheet has two pages on mobile and shows all 60 numbers on desktop. Tapping a visible tile shows the sort/compare actions inline below the public tiles, and choosing compare makes the hand cards directly selectable; tapping a hand card edits its draft; the `+` opens the inline colour choices below the visible tiles. The **GOT FIVE!** button shows the draft count and opens a confirmation panel with the five numbers. Sort clues show only their value; comparison clues show their dots with a green `=` or red `≠`. The turn log, opponents and rules live in the menu drawer. Draft values only offer numbers that are still possible for that color, and fill themselves when only one remains. Reveal choices show how many tiles are left in each color. A six-step tutorial replays the turn screen — sheet, public tiles, hand and GOT FIVE — with the relevant area highlighted and a step-by-step coach.

**Safety on a shared device.** A step strip (`Reveal · Tile · Clue · End`) and a phase-specific hint show what to do next; compare mode is labelled explicitly. A toast offers **Undo** for the last action of the turn (reveal, clue, comparison, manual crosses and draft edits); clearing manual crosses, ending a turn, replaying and quitting are confirmed. The GOT FIVE! button stays disabled until the five draft numbers are filled, and the confirmation panel shows each tile's colour and rejects numbers of the wrong colour. The top bar has a `?` help shortcut; the menu also offers the tutorial and **Quit game** (the save is kept), and the pass screen has the same exit. The AI turn screen has Skip and Retry controls. Engine and AI errors are translated.

The render loop preserves scroll position and keyboard focus. The sheet shows 6 numbers per colour on each of its two mobile pages and reports the remaining candidate count on each hand card; point pips are enlarged. The notes screen uses the same sheet as the turn screen. The home screen shows the saved game's players, turn and date, and the final-table review has a step slider with arrow-key support.

In **Solo vs AI**, the AI plays its turns automatically. It is a local solver with no network or LLM: it never sees its own numbers, keeps candidate numbers per color and only calls GOT FIVE! when a unique solution is consistent with its clues. Its turn screen is public and never shows a human stand.

The interface, rules and game log are available in **French, English and Polish**. The browser language is used on first launch, then the choice is remembered. A flag dropdown (FR/EN/PL) is available on every screen.

At the end of the game, **View final table** reveals every stand, each player's call and the full action log. A point-of-view selector and a step selector let you review the game from any player's perspective. At each step, the sheet shows that player's manual crosses and draft for a human, or the candidate numbers and elimination reasons for the AI. Turn history is recorded for games started with this version; older saves show the final sheet only.

## Run the game

The service worker and ES modules require an HTTP server (do not open `index.html` by double-clicking):

```bash
# from the project directory
python3 -m http.server 8000
```

Open <http://localhost:8000/>. To install the PWA, use the browser's install button.

## Test the engine

```bash
npm test
```

The tests cover the 60 tiles, setup, clues, calls, eliminations, the last-player rule, the AI decisions and the translation keys for every supported language.

## Project layout

- `index.html` — entry point.
- `styles.css` — responsive interface.
- `js/tiles.js` — the 60 tiles (color, number, dots).
- `js/engine.js` — pure game-rule engine, testable without a browser.
- `js/bot.js` — local AI deduction solver, without access to its own stand.
- `js/i18n.js` — French, English and Polish translations, language detection and localized log.
- `js/app.js` — screens, interactions, AI turns and save handling.
- `js/storage.js` — versioned local save.
- `js/version.js` — build version injected by the Pages workflow.
- `sw.js` + `manifest.webmanifest` + `icons/` — offline support and installation.
- `tests/engine.test.js`, `tests/bot.test.js` and `tests/i18n.test.js` — engine, AI and translation tests.
- `regles-got-five-simplifiees.md` — simplified rules (French).
- `PLAN.md` and `PLAN-IA.md` — HTML and AI implementation plans (French).

## Offline

After the first online load, the app is cached and works without a network. A normal reload in airplane mode works; a forced reload that bypasses the browser cache may fail, which is expected.

When updating files, change `CACHE_NAME` in `sw.js` to force the cache to refresh. The Pages workflow also stamps the cache name with the deployed commit SHA.

## Known limitations

- **Privacy.** On a shared screen, privacy relies on players looking away. The full game state is stored in the browser: a curious player can inspect it with developer tools.
- **Out-of-turn calls.** Deliberately not implemented: a player can call GOT FIVE! only during their turn.
- **Review history.** Turn-by-turn history is recorded for games started with this version; saves created earlier only show the final sheet in the review.
- **AI.** Solo 1v1 is implemented. Mixed human + AI games and 3–4 player games with AI are not offered yet.
- **Network multiplayer.** Not included.
- **Artwork.** No official Blue Orange graphic assets are reused. Unofficial version, for personal use.

## Rules source

Official Blue Orange rules, 2026 edition:
<https://blueorangegames.eu/wp-content/uploads/2026/02/GOT-FIVE_RULES-FR.pdf>
