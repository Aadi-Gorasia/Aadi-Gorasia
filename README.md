<div align="center">

# Aadi Gorasia

**Software · Mechanical engineering · Writing**

Pune, India

[Portfolio](https://aadigorasia.vercel.app/) · [Play SOX](https://soxc.vercel.app/) · [Paler Ecrite](https://palerecrite.vercel.app/)

</div>

I’m a student in Pune, India, interested in building software, mechanical engineering and writing. The project that taught me the most is [SOX](https://github.com/Aadi-Gorasia/SOX), a game I started building in August 2025. I’m still working on it.

## SOX engineering notebook

A small look at the decisions behind the game, with a reproducible benchmark and a routing puzzle.

### What symmetry buys

In one symmetric opening fixture, the engine documentation reports the same depth and score with fewer searched nodes when symmetry reduction is enabled.

| Search | Nodes |
| --- | ---: |
| Without symmetry reduction | 1,492 |
| With symmetry reduction | 376 |

That is about **75% fewer nodes in this fixture**. It does not establish a general speedup or playing-strength rating. [Benchmark notes and reproduction instructions](https://github.com/Aadi-Gorasia/SOX/blob/main/server/engine/README.md#verification)

<details>
<summary>Try a routing puzzle</summary>

In Ultimate Tic-Tac-Toe, your chosen cell sends the opponent to the corresponding sector. Suppose you play in the bottom-left cell of a sector, and the bottom-left sector is already won.

**Where may your opponent play?**

<details>
<summary>Reveal the answer</summary>

In any unfinished sector. A completed destination releases the forced-board constraint. The legal cells within the chosen sector still apply.

[Read the engine’s routing rules](https://github.com/Aadi-Gorasia/SOX/blob/main/server/engine/README.md)

</details>
</details>

<details>
<summary>How a move is encoded</summary>

The engine uses a flattened index. With zero-based sector and cell indices, a move is `sector * 9 + cell`. This small Python example reverses the encoding.

```python
def decode_move(move: int) -> tuple[int, int]:
    if not 0 <= move < 81:
        raise ValueError("Move must be between 0 and 80")
    return divmod(move, 9)

assert decode_move(38) == (4, 2)
```

The index identifies a square. The game state must still establish whether that square is legal.

</details>

## SOX — my first real full-stack project

SOX began with Ultimate Tic-Tac-Toe, a game I played with friends at school. I wanted to make a place where we could play it online. The [first full-stack commit](https://github.com/Aadi-Gorasia/SOX/commit/52b1607aaa4f89fb836dbd38da0f3111a443f0ee) dates to 3 August 2025. I built the client in React and connected it to a Node.js, Express and Socket.IO server with MongoDB for persistent data.

That first version became my introduction to almost every layer of a web application. A move on one screen had to arrive on the other. A player who refreshed needed to get back into the game. Accounts, clocks and results all had to agree with the server. Working through those problems taught me how the pieces fit together.

### How the interface and game grew

- **2025 · Getting it playable.** The early [version commits](https://github.com/Aadi-Gorasia/SOX/commits/main/?since=2025-08-01&until=2025-12-31) trace the first working build and several December revisions.
- **Spring 2026 · Redesigning the board.** I revised the game and authentication screens, [redid the UI in April](https://github.com/Aadi-Gorasia/SOX/commit/1aad0fb2ce69b5419a51008d68476af986e93fa3), and worked on socket updates and restoring games after a reload.
- **Autumn 2026 · Making it a place to train.** I added puzzles, game archives, move-by-move reviews, rating history and profiles. Themes grew into board palettes and mark styles, with preferences synced to accounts. I also revisited mobile layouts and the public landing page.
- **Late 2026 · Making the experience hold together.** I [simplified navigation and game screens](https://github.com/Aadi-Gorasia/SOX/commit/24cb4315cde55e4d750e24919f839fdf19e9899a), enlarged the playing and review boards, and worked on reconnection, session recovery and accessible interaction. Multiplayer state and result settlement now use shared MongoDB transactions.

The result is a playable beta with rated and private matches, chat, tournaments, puzzles, computer opponents and saved reviews. The [engine](https://github.com/Aadi-Gorasia/SOX/blob/main/server/engine/README.md) helps power the computer play and analysis through bounded search. Its evaluations are estimates unless a result is proven. The [readiness report](https://github.com/Aadi-Gorasia/SOX/blob/main/docs/READINESS.md) records the checks and remaining limitations.

[Explore SOX](https://github.com/Aadi-Gorasia/SOX) · [See the full commit history](https://github.com/Aadi-Gorasia/SOX/commits/main/)

### Inside a live match

```mermaid
flowchart LR
    A["React client"] <-->|"Socket.IO"| B["Express / game service"]
    B <-->|"Transactions"| C[("MongoDB")]
    B -->|"Analysis tasks"| D["Search workers"]
    D -->|"Evaluations"| B
```

The server owns match state and clocks. When a player reconnects, the client waits for fresh state before accepting another move. Search workers handle bounded analysis, and reviews distinguish estimated evaluations from proven outcomes.

<details>
<summary>Selected engineering decisions</summary>

- [Persistent multiplayer state](https://github.com/Aadi-Gorasia/SOX/commit/b0e09e1ef2399938cbea406772ae00b3c420273b) — transactional result settlement and recovery tests.
- [Interface redesign](https://github.com/Aadi-Gorasia/SOX/commit/24cb4315cde55e4d750e24919f839fdf19e9899a) — consistent navigation and game-focused layouts.
- [Session recovery](https://github.com/Aadi-Gorasia/SOX/commit/f988b57c7755a49e7bcd241173fe427e52dcc369) — session hardening and offline review recovery.

</details>

## Other work

### [JEE Study Hub](https://github.com/Aadi-Gorasia/JEEStudyHub)

I built a local study workspace to bring coursework, module PDFs, tests and daily practice together. It indexes source questions, plans packets and supports review and reporting. Its predecessor, [JEEPrepAgent](https://github.com/Aadi-Gorasia/JEEPrepAgent), is archived so the expanding workflow can live in one maintained project.

### [Jarvis](https://github.com/Aadi-Gorasia/Jarvis)

An experiment in making a Mac menu-bar assistant useful in daily work. It combines a local wake word, voice interaction and delegated tasks. I’ve been exploring interruption and background work so the assistant can stay responsive while a task runs.

### [Portfolio](https://github.com/Aadi-Gorasia/PortfolioWebsite)

My own React and Vite site, where I keep longer project notes and experiment with motion, typography and responsive layouts. I use it to document the decisions behind the work.

### [Pathfinding visualizer](https://github.com/Aadi-Gorasia/PathFindingAlgorithm)

A Python and Pygame visualizer of A* search. It draws the explored cells and the resulting path so I can see how the algorithm makes progress.

### How Study Hub fits together

```mermaid
flowchart LR
    A["Telegram coursework"] --> C["Source index"]
    B["Module PDFs"] --> C
    C --> D["Daily planner"]
    D --> E["Practice packets"]
    E --> F["Review and reports"]
```

The workflow keeps source references with questions so I can trace a packet back to its material. I moved from the earlier agent to Study Hub as indexing, verification and reporting became more important.

## Beyond coding

I’m also interested in mechanical design and CAD, including my [AERODECK project notes](https://aadigorasia.vercel.app/#/projects/aerodeck). I write poetry at [Paler Ecrite](https://palerecrite.vercel.app/). Both give me ways to explore ideas beyond the projects here.



## Links

- [Portfolio](https://aadigorasia.vercel.app/) — project notes, writing and more about me
- [Paler Ecrite](https://palerecrite.vercel.app/) — my poetry
- [Play SOX](https://soxc.vercel.app/) — the live game
