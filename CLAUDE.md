# Crunch Chess

Crunch Chess (short name "Crunch", formerly KingCrunch Chess Coach) is a phone-first chess coaching web app. The player types their chess.com username; the app pulls their public games, reviews each one with Stockfish in the browser, and coaches them (biggest leak, move ratings, lessons, puzzles, opening drills, streak). No server, no accounts: every player's data lives in their own browser's localStorage.

Live at https://shritany.github.io/kingcrunch-chess/ (GitHub Pages, deployed from `main`, root folder). The repo keeps its old name for now.

The localStorage keys keep the old `kc-` prefix (`kc-coach-state`, `kc-inbox`, `kc-pulled`, `kc-theme`, `kc-last-user`, `kc-state-*`). Never rename them: existing players would lose their data.

## Files

- `index.html`: the whole app (HTML, CSS and JS in one file, about 2,000 lines). This is the source of truth. There is no build step.
- `sw.js`: service worker. Network-first for the page (the saved copy if the server is slow or answers with an error), cache-first for everything else.
- `chess.js`: chess.js 0.10.3 (move generation, PGN parsing). Exposes a global `Chess`.
- `sf18.js` + `sf18.wasm`: Stockfish 18 lite (single-threaded), run as Web Workers. `stockfish.js` is Stockfish 10 (asm.js), the fallback for devices without WebAssembly.
- `manifest.webmanifest`, `icons/`: home-screen app metadata.
- `icons/logo.svg`, `icons/logo-dark.svg`: the full logo, with a ? and a ! as crumbs. For large uses only; small sizes use the plain cookie.
- `icons/preview.png`: the link preview image (1200×630). The `og:` tags in `index.html` need full addresses, so update them if the site moves.
- `fonts/`: Inter Tight and Kode Mono, weight 400, latin subset (woff2), with their SIL OFL license texts. Self-hosted: the app loads nothing from Google. New font files go in `SHELL` in `sw.js`.
- `LICENSE`: GPL-3.0, because the app ships Stockfish.

## Shipping a change

1. Edit `index.html`.
2. Bump `CACHE` in `sw.js` (`chess-coach-vNN` → `vNN+1`). Without this, installed copies can keep serving the old files.
3. Commit and push to `main`. Pages deploys in about a minute (`gh run list -R ShritanY/kingcrunch-chess -L 1` shows the deploy run).

Users get the update the next time they fully close and reopen the app.

## Where things are in index.html

Search for these names rather than trusting line numbers.

- `save`, `commit`, `take`, `hear`, `catchUp`, `follow`, `replaceState`: saving, with several tabs open. See the saving rule below.
- `clean`, `cleanInbox`: check everything read back from storage or a backup. See the rule below.
- `PHASES`, `SCHED`, `tasksFor`: the 4-phase training plan and the daily suggestions.
- `renderLeak`, `findLeak`, `LEAKS`: the "Your biggest leak" card on Home. It counts mistake kinds across the 10 most recent reviewed games.
- `renderHome`, `renderCard`, `bestOf`, `streak`, `playedOn`: Today screen, player card (its bottom-right corner shows the best rating in the class in use: `S.best` from chess.com stats, else the highest rating the app has seen), streak (days with at least one finished chess.com game).
- `pull`: syncs from the chess.com public API (stats, archive list, last 2 monthly archives, fetched one at a time, and older ones only when there's nothing recent to review). Fills `S.played` (streak), the rating and the review queue (`inbox`). A failed sync waits a minute before `pull(false)` tries again (`lastTry`, `lastErr`); "Check now" (`pull(true)`) always retries.
- `rc`, `rated`, `pickClass`, `classOf`, `PROV_RD`: which rating the app coaches from. See the rating rules below.
- `resultFor`, `DRAW_CODES`, `LOSS_CODES`, `isStandard`, `wanted`: which games count and which get reviewed.
- `placeByRating`, `phaseFor`: the starting phase. See the rating rules below.
- `toast`, `placeToast`, `hideToast`: toasts. See the toast rule below.
- `getJSON`: every chess.com request. 15-second time limit, one retry on a network error, retries on 429.
- `bgReview`: reviews queued games from the last 3 days, newest first, while the app is open.
- `buildReview` → `analyzeGame` → `recheck`: the engine review. Searches every position across a pool of up to 4 workers (`engine`, `evalFen`), then searches flagged moves again, deeper.
- `moveClass`: move ratings (Brilliant, Great, Best, Excellent, Good, Inaccuracy, Mistake, Miss, Blunder, Forced). The cut-offs follow chess.com's published expected-points bands; the rest is our own.
- `explainMove`, `writeReview`, `LESSON`: turn engine output into plain-English reasons ("left your rook on a6 hanging, and 30.Bxa6 wins it") and the per-game lesson.
- `glide`: call it right after drawing a board, and pieces slide there from the position that board showed before (replay, opening trainer, steps of the walkthrough). Taken pieces fade out, and arrows and the rating badge (the `.ar` layer in `boardSVG`) appear once the move lands. `ms` 0 just records the position: used for the first draw and while dragging the graph. In the replay the coach line is worked out after the slide (`STEP`), and the next move's line in the pause after that, because doing it during the slide makes a phone stutter.
- `whySteps`, `mountWhy`: a mistake shown on the board in a few steps, one plain sentence each (in a review: what went wrong, then what works; after a solved retry: what works first, starting from the board the player is looking at). Used after a retry and by "Show me why" in a review. Every reason is worked out from the position. If `purpose` can't find one, it asks `ideasOf`, and otherwise just names the move rather than guessing.
- `crunchOn`, `crunchTo`, `crunchDone`: the review screen while a game is reviewed. The `#cookie` svg holds six drawings (whole, four bites, crumbs) and shows one at a time, following real engine progress. When done it lists up to three key moments. "Review all" skips the done screen. The name is a pun on this: use "crunch" for the act of reviewing here, and "review" everywhere else so new players understand it.
- `renderGame`, `renderReplay`, `boardSVG`: the game review screen, advantage graph, replay board and coach card (`#gCoach`). Arrows: green = best move, only after a move that could be improved; red = what a mistake allows; violet (`--chance`) = the player's chance after an opponent's slip. Red and violet show only when the sentence is about that reply (`SHOWS`). "Show me why" plays the walkthrough in the board's place, and "Try it yourself" opens that one mistake as a puzzle.
- `evalNum`, `evalsOf`: the engine's number, always on its own ("−4.2", "You mate in 3"). From the player's side: plus means the player is better, also as Black. It already says who's better, so the text next to it never does ("You're losing", "slightly better"). Say what the move did instead. A slip shows the number before and after, and the walkthrough's two tabs each carry theirs.
- `coachAt`, `coach`, `ideasOf`, `sayIdeas`: the coach line under the replay board, for every move of both players. A sound move gets what it does (attacks, protects, pins, trades, develops). A slip gets what it allowed or missed, then what was better and why. Each claim is looked up on the board first. A move with no reason found is called quiet. Book moves use the opening trainer's note (`bookNote`). Lines are worked out when shown and kept in `rp.say`, never saved.
- `momentRow`, `momentSay`: the "Big moments" list under the replay, and the list when the crunch is done. A row jumps the one board on the page. Reviews saved before `mv` existed have no replay and keep a small board per moment (`.moment`).
- `OPENINGS`, `renderOpenings`, `opStart`, `opTap`: the opening trainer (Learn and Drill). Lines were checked with Stockfish 16 at depth 16 so the player's side never drops more than 0.45 pawns.
- `pzLoad`, `pzRender`, `pzTry`: in-app puzzles from the Lichess puzzle API (CC0), or from the player's own missed chances when offline.
- `retryList`, `retryMark`, `deckOf`, `pzJudge`: the player's own mistakes as puzzles that come back. See the retry rules below.
- `stampClock`, `clockAt`, `rushed`: chess.com clock times (`g.ck` seconds left per move, `g.ci` base and increment; `t` used and `l` left on each moment). Daily games have none.
- `ratedHist`, `S.hist`: the rating graph on Games.
- `withCoords`: file and rank labels on the big boards.
- `route`, `screenOf`, `renderScreen`, `renderVisible`: hash routing (`#home`, `#games`, `#game-3`, `#puzzle-fork`, `#open-london`, `#day-2026-12-21`, …).
- `gid`, `gameIds`, `loggedIds`: match chess.com games. See the gotchas below.

## Things that will bite you

- **Two ids per chess.com game.** The API's `url` uses a number (`/game/live/188459157188`), but the `[Link]` tag inside the PGN uses a UUID (`/game/live/cbd2a427-…`). Always match games through `gid()` and `gameIds()`, never by comparing raw URLs. Getting this wrong made the app review the same game in an endless loop, and made pasted games overwrite each other.
- **Background work must not redraw a board in use.** `renderVisible()` skips the puzzle, opening, game, review and session screens on purpose. Redrawing them resets the user's progress.
- **Ratings come from chess.com stats only.** A PGN's `WhiteElo`/`BlackElo` is the rating *before* that game, so it must not overwrite the stats rating.
- **`S.hist` is for the graph only.** It holds the rating the API lists with each game, so the graph works from the first visit. Never show it as the current rating, the best rating or a gate value.
- **Several tabs share one saved copy.** Never write `kc-coach-state` directly: change `S`, then call `save()`. It notes what this tab changed (`commit`), starts from what is stored now and puts those changes on top (`take`), so nothing another tab saved is undone. Other tabs hear through the `storage` event and again on focus and on each route. The bookkeeping lives in `S.tabs` (whose saves a copy holds), `S.epoch` (last restore) and `S.picked` (when the username was chosen); old saves and backups have none of these and still load. To swap in a whole other state (a restore or another player) use `replaceState`, never `S=…; save()`.
- **Saved data is checked on the way in.** Storage, another tab and a pasted backup can all hold damaged or edited data, so nothing gets into `S` or `inbox` without `clean` or `cleanInbox` (`load`, `parseState`, `readInbox` and both restores call them). They list the form of every field: a value that doesn't fit is left out and the rest is kept. When you add a saved field or allow a new value, add it there, or it won't be checked, or the new value will be dropped. An unlisted field is kept as is, because a newer version in another tab may have saved it.
- **Saved text never goes in `innerHTML`.** Use `textContent`, or a value from our own fixed list (`resOf`, `Q`). This holds even for fields `clean` checks. What the app works out about a game (`replays`) stays in a `WeakMap`, not on the game.
- **Today's practice list can change under you.** Another tab can switch the week type while a task is on screen. A task's position in `tasksFor` is only good until the next save heard, so the practice screen finds its task by name (`sessTask`, `sessFind`) and adds it to today's list if it's gone.
- **`S.games` can change under you.** After any `await` or `save()`, find a game again with `S.games.indexOf(g)`; the object stays the same, its number may not. `keepPlace` moves this tab's `#game-N` links along, and `game-none` stands for a game that was removed in another tab.
- **Removed games stay removed.** Removing or skipping a game puts it in `S.skipped` (`skip`, `unskip`, `skippedAt`), so no sync or review that was already running brings it back. Pasting it again on purpose does.
- **Another tab can change the username.** A tab with a board in use (`IN_USE`) or a review running stays with its player and saves to `kc-state-<user>` (`away`) until the board is left. Don't sync or start background reviews while `away`.
- **Retrying mistakes.** `S.retry.k` maps a puzzle key to `[clean solves in a row, next date]`: back in 3, 7 and 21 days after clean solves, tomorrow after a miss or a hint, fixed after the fourth. Today offers 5 a day (`RETRY_DAY`). `#puzzle-retry`, `#puzzle-game-3` and `#puzzle-game-3-24` (one mistake, by its `ply`) are fixed lists (`pzDeck`); extra practice on one that isn't due doesn't move its date.
- **More than one move can be right.** In a puzzle from the player's own game, a move that isn't the review's pick goes to the engine (`pzJudge`) and counts if it costs under 5 points of win chance. If the engine can't run, it is not counted as a miss. Lichess puzzles have one answer.
- **Phase goals follow the class in use** (`gateClass`): rapid, blitz or daily. Bullet players work toward rapid.
- **The rating is per time class.** `S.ratings` entries are keyed by class (`{d, rapid:1050, blitz:880}`), and `S.rc` names the class in use. Always read ratings through `rated()`, never `x.rapid`. `pickClass` uses rapid if the player has a rapid rating and played rapid in the pulled months (or played nothing); otherwise the class they played most among those with a rating. The card and the Games header name the class.
- **Provisional ratings.** `S.prov` is set when the stats `rd` is above `PROV_RD` (110, the Lichess line; chess.com doesn't publish its own). Show "provisional" next to the rating wherever it appears.
- **Time class, not base time.** Rapid means chess.com's `time_class`. When it's missing (pasted games, old saves), `classOf` applies chess.com's rule: base + 40 × increment, under 180s bullet, under 600s blitz. So 5|10 is rapid.
- **Which games get reviewed (`wanted`).** Rapid and daily always ("Rapid and slower"). Blitz only with "Blitz too", or when `pickClass` picks blitz. Bullet and variants never, and neither are games given up before both sides moved (`hasMoves`).
- **Older games.** When nothing from the last 14 days can be reviewed, `pull` offers the 5 most recent games that can be (`OLDER`), looking back over up to 6 months the player played in (`MONTHS_BACK`). They carry `old` in the queue, are labeled as older on Games, and are never reviewed on their own.
- **An empty Games screen says why.** `pull` stores the reason in `S.none` (`none`, `bullet`, `variant`, `both`, `blitz`, `other`, or `''` when there is something to review), and `whyEmpty` and `NOTHING` turn it into a sentence with a next step. After a failed sync it says nothing: the sync line already reports that chess.com couldn't be reached, which is not the same as having no games.
- **Starting phase.** `placeByRating` uses the rapid rating, else blitz. Daily ratings run higher than rapid and bullet says little, so players with neither start at phase 1. It runs once per player (`S.placed`).
- **Standard chess only.** Variant games (`rules` other than `chess`) count nowhere. Result codes follow chess.com's published list; an unknown code is ignored, not counted as a loss.
- **Toasts never cover a tap target.** On Today, Games and Plan a toast docks in the tab bar's slot (`body.toasting` hides the tab links but keeps the bar's background over the content behind it). Elsewhere `placeToast` puts it in the lowest gap with no button, link, input, `summary`, graph or puzzle board under it, and re-places it on scroll, resize and route change. Elements inside closed `<details>` are skipped through `checkVisibility()`. When a screen is full of big-moment rows and has no gap, the toast sits over a row and taps go through it (`.toast.thru`). A new kind of tap target needs adding to `TAPS`.
- **A sync belongs to the user who started it.** `pull` drops its results if the username changed mid-way, and `buildReview` takes `prog.user` for the same reason.
- **chess.com's API has no JSONP and no move labels.** Accuracy comes through only for games the player reviewed on chess.com (the `accuracies` field), and is shown as "chess.com accuracy".
- **chess.com's terms** ask apps built on their API not to copy their board colours, piece designs, move-classification glyphs or feature names such as "Game Review". Keep our own maple and walnut board, our own glyphs, and wording like "game review" in lowercase prose only.
- **Credits** live under Plan → About and in README.md: Stockfish (GPL-3.0, linked to its source), the Lichess puzzle database (CC0), the Cburnett pieces from Wikimedia Commons (CC BY-SA 3.0) and the fonts (SIL OFL). Keep them. About also holds the privacy note and the "Send feedback" link to GitHub Issues. Never put an email address in the app.

## Testing

There are no automated tests in the repo. What has worked:

- Serve the folder (`python3 -m http.server`) and drive it with Playwright at a 390×844 phone viewport.
- Stub `https://api.chess.com/**` and `https://lichess.org/**` with `page.route` to test errors (404, 410, 429, 500, a request that never answers, going offline), username switching mid-sync, empty accounts and odd result codes.
- Seed state through `localStorage` (`kc-coach-state`, `kc-inbox`, `kc-pulled`, `kc-theme`) before reload.
- A full engine review of a 35-move game takes about 15 seconds on 2 cores.

## Style

- Fonts: Inter Tight (UI, headings) and Kode Mono (labels, numbers), both weight 400, self-hosted from `fonts/`. Accent caramel `#E0A04F` (`--accent`), with `--accent-ink` for caramel text. Violet `#B59DFD` (`--chance`) is only for the player's chance on the board, because caramel disappears on the maple and walnut squares. The logo is the bitten checkerboard cookie (`#mk`). Text colours meet WCAG AA, and tap targets are at least 44px.
- Copy is written as a coach: short, specific, past tense for what happened in a game, plain words ("evaluation", not "eval"). Never explain a mistake with a line of notation: say what the pieces do, and show it on the board. American spelling.
- Commit as `ShritanY`.
