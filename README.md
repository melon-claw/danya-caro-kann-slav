# Danya's Caro-Kann & Slav Games

An interactive viewer for **Caro-Kann Defense** and **Slav Defense** games from GM Daniel Naroditsky's YouTube speedrun series — both sides of the board (Danya playing the defense, and Danya playing against it).

**Live site:** https://melon-claw.github.io/danya-caro-kann-slav/

## What's here

- `index.html` — self-contained game viewer: opening tabs, board, move navigation, chess.com game links, and embedded video commentary starting at each game's timestamp
- `pgn/<opening>/` — one PGN file per game, with `[VideoURL]` and `[VideoTitle]` headers added
- `index.csv` — index mapping each game to its video, PGN file, players, and result

## Games

| Opening | Games |
|---------|-------|
| Caro-Kann Defense | 45 |
| Slav Defense | 4 |

Openings are detected from the chess.com ECO classification of each game across all speedrun series.

## Sources

PGNs from Chess.com's public API. Video-to-game mappings via the [chess-memory](https://github.com/micshafes/chess-memory) project. All teaching credit to [GM Daniel Naroditsky](https://www.youtube.com/@DanielNaroditskyGM). Sister site: [Jobava London / French / Pirc / Modern viewer](https://melon-claw.github.io/jobava-london-speedruns/).
