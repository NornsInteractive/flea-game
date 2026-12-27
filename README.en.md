# Flea Game

[简体中文](README.md) · English

A mirror/fork of [Huazie's Flea Game](https://github.com/huazie/flea-game), a collection of accessible browser mini-games implemented with HTML, CSS and JavaScript. Original authorship, artwork and MIT license are retained.

## Games (upstream status)

| Game | How it plays | Status |
| --- | --- | --- |
| [Sudoku](shudu/) | Number logic puzzles, difficulties and saves | Complete |
| [2048](2048/) | Merge equal tiles | Complete |
| [Snake](snake/) | Move, eat food and avoid walls/self | Complete |
| [Memory](memory/) | Match pairs | Complete |
| [Minesweeper](minesweeper/) | Deduce safe squares | Complete |
| [Tetris](tetris/) | Stack falling blocks | Complete |
| [Gomoku](gomoku/) | Make five in a row | Complete |
| [Match 3](match3/) | Match identical items | In development |

The upstream table's development/game difficulties range from easy to expert; see each game's README for controls. This mirror does not claim new game-by-game testing.

## Play locally

```bash
git clone https://github.com/NornsInteractive/flea-game.git
cd flea-game
npm install
npm start
```

Open the printed/browser URL. Choose Snake, use arrow keys or touch controls, eat food and avoid collisions. Space pauses/resumes and R restarts. Use `npm run dev` for cache-disabled development. No account/backend; LocalStorage saves game progress/high scores where implemented. Clearing site storage can erase local scores; cross-device sync is not guaranteed.

## Add another game

`config/games.json` is the catalog. Add an authorized game and its assets in a dedicated folder, then include an entry with `id`, `name`, `description`, `link` (e.g. `my-game/index.html`), `status` and `images.light`/`images.dark`. Update the root game list and its own README. The root [index.html](index.html) dynamically renders the catalog from this file. Preserve relative paths.

Deploy the complete root static directory with `assets/`, `config/` and game folders to a static host you control. If file:// prevents the catalog loading, use the static HTTP server. Images/styles missing? Check that assets were copied together.

[MIT license](LICENSE), copyright Huazie. Upstream contributions remain credited. No fresh game run or deployment performed.
