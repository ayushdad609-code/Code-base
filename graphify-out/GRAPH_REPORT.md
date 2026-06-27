# Graph Report - Code-base  (2026-06-27)

## Corpus Check
- Corpus is ~573 words - fits in a single context window. You may not need a graph.

## Summary
- 7 nodes · 8 edges · 2 communities
- Extraction: 62% EXTRACTED · 38% INFERRED · 0% AMBIGUOUS · INFERRED: 3 edges (avg confidence: 0.88)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- [[_COMMUNITY_Game Logic and UI|Game Logic and UI]]
- [[_COMMUNITY_Project Configuration and CI|Project Configuration and CI]]

## God Nodes (most connected - your core abstractions)
1. `gameLoop` - 7 edges
2. `Python CI` - 2 edges
3. `Pygame Snake` - 2 edges
4. `pygame` - 2 edges
5. `our_snake` - 1 edges
6. `message` - 1 edges
7. `show_score` - 1 edges

## Surprising Connections (you probably didn't know these)
- `Pygame Snake` --references--> `gameLoop`  [INFERRED]
  README.md → main.py
- `Python CI` --references--> `gameLoop`  [INFERRED]
  .github/workflows/ci.yml → main.py
- `Python CI` --references--> `pygame`  [INFERRED]
  .github/workflows/ci.yml → requirements.txt
- `Pygame Snake` --references--> `pygame`  [EXTRACTED]
  README.md → requirements.txt

## Import Cycles
- None detected.

## Hyperedges (group relationships)
- **Pygame Display Globals Usage** — main_our_snake, main_message, main_show_score, main_gameloop [INFERRED 0.95]

## Communities (2 total, 0 thin omitted)

### Community 0 - "Game Logic and UI"
Cohesion: 0.67
Nodes (4): gameLoop, message, our_snake, show_score

### Community 1 - "Project Configuration and CI"
Cohesion: 0.67
Nodes (3): Pygame Snake, pygame, Python CI

## Knowledge Gaps
- **3 isolated node(s):** `our_snake`, `message`, `show_score`
  These have ≤1 connection - possible missing edges or undocumented components.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `gameLoop` connect `Game Logic and UI` to `Project Configuration and CI`?**
  _High betweenness centrality (0.833) - this node is a cross-community bridge._
- **Why does `Python CI` connect `Project Configuration and CI` to `Game Logic and UI`?**
  _High betweenness centrality (0.133) - this node is a cross-community bridge._
- **Why does `Pygame Snake` connect `Project Configuration and CI` to `Game Logic and UI`?**
  _High betweenness centrality (0.133) - this node is a cross-community bridge._
- **Are the 2 inferred relationships involving `gameLoop` (e.g. with `Pygame Snake` and `Python CI`) actually correct?**
  _`gameLoop` has 2 INFERRED edges - model-reasoned connections that need verification._
- **Are the 2 inferred relationships involving `Python CI` (e.g. with `gameLoop` and `pygame`) actually correct?**
  _`Python CI` has 2 INFERRED edges - model-reasoned connections that need verification._
- **What connects `our_snake`, `message`, `show_score` to the rest of the system?**
  _3 weakly-connected nodes found - possible documentation gaps or missing edges._