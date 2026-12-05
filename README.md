# Aadi Gorasia

### Real-time games, search algorithms, and tools I use to study

I started SOX to put a game I played with school friends online. It turned into a project about how to search a board efficiently, how to recover a match after a dropped connection, and how to explain a computer opponent’s moves to a player.

[Play SOX](https://soxc.vercel.app/) · [Portfolio](https://aadigorasia.vercel.app/) · [Poetry](https://palerecrite.vercel.app/)

## SOX | From school game to multiplayer system

[![SOX benchmark on one symmetric opening: 1,492 nodes without symmetry reduction and 376 with it, at identical depth and score.](./assets/sox-search.svg)](https://github.com/Aadi-Gorasia/SOX/blob/main/server/engine/README.md#verification)

- **Search.** The engine skips rotated and reflected alternatives when they lead to equivalent positions at the root. In one opening fixture, it examined about 75% fewer nodes at the same search depth and score.
- **Match recovery.** A player can reconnect to a live match while the same server process is running. The match can still be lost if the backend restarts. That boundary is documented in the repo.
- **Move review.** The review shows the engine’s best line, search depth, and proof status so a player can see how much the engine established about a position.

[Source code](https://github.com/Aadi-Gorasia/SOX) · [Engine notes](https://github.com/Aadi-Gorasia/SOX/blob/main/server/engine/README.md) · [Verification and release limits](https://github.com/Aadi-Gorasia/SOX#verification-and-release-limits)

## Other projects

| Project | Design decision |
| --- | --- |
| **[JEEPrepAgent](https://github.com/Aadi-Gorasia/JEEPrepAgent)** | I wanted one practice PDF for the day. The Python workflow builds it from coursework and uses Ollama on my Mac. In a pilot, the workflow withheld a grading verdict when it couldn’t verify where the worksheet questions began and ended. |
| **[A* Pathfinding Visualizer](https://github.com/Aadi-Gorasia/PathFindingAlgorithm)** | The Pygame visualizer draws the cells A* explores separately from the final route, so you can see the search as well as its result. |
