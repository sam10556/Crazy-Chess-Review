# Chess Game Review

A free chess game analyzer that runs in your browser. Paste a PGN and get move-by-move feedback. No account or membership needed.

## Features

- Stockfish 18 lite analysis, with Stockfish 10 as a backup
- Move labels: Brilliant, Great, Best, Excellent, Good, Book, Inaccuracy, Mistake, Miss and Blunder
- Accuracy score and a rough game rating for both players
- Evaluation bar and graph, best-move arrow and top two engine lines
- Opening names from the Lichess opening list
- Move animation, sounds, autoplay and board flip

An internet connection is needed to load the chess rules library (and the backup engine).

## Known limitations

- Accuracy, move labels and game rating use this project's own formulas. They will not match Chess.com.
- Game rating is a rough estimate. It assumes 1200 when the PGN has no rating.
- Some games have produced unexpected accuracy scores, which are still being investigated.
- Brilliant only checks whether the moved piece was sacrificed.
- The file is about 10 MB, so the first load can be slow.

## Roadmap

- Original theme inspired by Mikhail Tal's attacking style
- Better design and sounds
- Shareable game card
- Tactics and strategy stats

## Credits

- Engine: [Stockfish.js](https://github.com/nmrugg/stockfish.js) (GPLv3)
- Rules: [chess.js](https://github.com/jhlywa/chess.js)
- Openings: [Lichess chess-openings](https://github.com/lichess-org/chess-openings) (CC0)
- Pieces: cburnett set by Colin M.L. Burnett (GPLv2+)

## License

GNU General Public License v3.0. See the `LICENSE` file.

This project is not affiliated with Chess.com or Lichess.
