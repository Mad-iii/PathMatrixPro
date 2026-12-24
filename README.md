# PathMatrix Pro

> Watch eight search algorithms explore the same grid, step by step.

**Live:** https://path-matrix-pro.vercel.app

![React](https://img.shields.io/badge/React-TypeScript-61DAFB?logo=react&logoColor=black) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

## Algorithms

| Algorithm | Idea | Shortest path? |
| --- | --- | --- |
| Breadth-first (BFS) | Explores layer by layer | Yes, when every step costs the same |
| Depth-first (DFS) | Goes deep before turning back | No |
| Uniform cost (UCS) | Expands the cheapest path so far | Yes |
| Depth-limited (DLS) | DFS with a depth limit | No |
| Iterative deepening (IDDFS) | Repeats DLS with a growing limit | Yes, when every step costs the same |
| Bidirectional | Searches from both ends until they meet | Usually, but not guaranteed |
| Greedy best-first (GBFS) | Follows the heuristic only | No |
| A* | Path cost plus heuristic | Yes, when the heuristic never overestimates |

## How it works

```mermaid
flowchart LR
    G[Draw walls, start and target] --> A[Pick algorithm and heuristic]
    A --> R[Generator yields one step at a time]
    R --> D[Grid redraws]
    D --> O{New obstacle appeared<br/>on the way?}
    O -- yes --> A2[Re-plan the route] --> R
    O -- no --> R
    R --> S[Path and statistics]
```

Every algorithm is a JavaScript generator, so the interface can control the speed and draw each step.

## Features

- Resizable grid with random walls at a density you choose
- Adjustable speed and step counter
- Dynamic obstacles that can appear during a run
- Choice of heuristic for A* and greedy search

## Getting started

```bash
git clone https://github.com/Mad-iii/PathMatrixPro.git
cd PathMatrixPro
npm install
npm run dev
```

## Project structure

```
algorithms.ts   the eight searches and the heuristics
App.tsx         grid, controls and animation
constants.ts    descriptions and colours
types.ts        shared types
```

## License

MIT. See [LICENSE](LICENSE).
