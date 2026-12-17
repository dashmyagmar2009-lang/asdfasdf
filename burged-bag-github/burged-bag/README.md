# Бүргэд баг — Mini Game Arcade

A responsive, GitHub Pages-ready mini-game website in Mongolian.

## Included games
- Chess — powered by chess.js 1.4.0; legal moves, check/checkmate, castling, en passant, promotion, undo, board flip and move history.
- Snake
- 2048
- Memory matching
- Tic-tac-toe (two players)
- Reaction test

## Publish with GitHub Pages
1. Create a new repository on GitHub (for example `burged-bag`).
2. Upload `index.html` and this `README.md` to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Choose branch **main** and folder **/(root)**, then Save.
6. Wait for GitHub Pages to publish your site. Your URL will look like `https://YOUR-USERNAME.github.io/burged-bag/`.

## Important note about offline use
The mini-games themselves run in the browser and do not need a server. The chess rules library is loaded from cdnjs, and the fonts are loaded from Google Fonts, so the first visit needs an internet connection. For a fully offline version, download the chess.js 1.4.0 browser build and place it in a local `vendor/` folder, then replace the chess script URL in `index.html` with `vendor/chess.min.js`. You can also remove the Google Fonts links to make the site fully self-contained apart from chess.js.

## Controls
- Chess: tap/click a piece, then a highlighted square. For promotion, choose a piece from the buttons.
- Snake: arrow keys or WASD; on-screen directional buttons also work.
- 2048: arrow keys or WASD.
- Memory: tap cards.
- Tic-tac-toe: two players take turns on the same device.
- Reaction: click the start button, then click the green panel as soon as it appears.

Scores for Snake, 2048 and Reaction are stored locally in the browser using `localStorage`.

## Chess library
Chess rules are provided by [chess.js](https://github.com/jhlywa/chess.js), version 1.4.0, under the BSD-2-Clause license. The website uses the browser build from cdnjs.
