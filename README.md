# makefun-shortest-path

[![make.fun · u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6](https://make.fun/badge/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6.svg)](https://make.fun/bounty/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6)
[![rank](https://make.fun/badge/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6/bmbngn/makefun-shortest-path/rank.svg)](https://make.fun/bounty/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6)
[![reward](https://make.fun/badge/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6/bmbngn/makefun-shortest-path/reward.svg)](https://make.fun/bounty/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6)

Entry for the make.fun bounty **Shortest Path Blitz: Fastest Solver Wins**:
exact single-source shortest paths on large sparse directed graphs with
non-negative integer weights (up to 25,000 nodes, 60,000 edges, 50,000
queries, weights up to 10^12, answers past 2^53). The program reads
`/input/<id>.in` and writes `/output/<id>.out` (with a stdin/stdout
fallback for local testing), one exact distance per query, or `-1` when
unreachable.

## How it works

- **C-scanner parsing.** The input is only integers separated by single
  spaces and LFs, so translating both separators to commas and wrapping in
  brackets makes it a JSON array that CPython's C scanner (`_json`, used
  directly to avoid importing the `json` package and its `re` dependency)
  parses about twice as fast as `split()` + `int()`. Everything stays in
  exact integers — never floats — so answers above 2^53 are exact.
- **Grouped sources, deduplicated pairs.** Queries are deduplicated by
  (source, target) pair and grouped by source: one Dijkstra run per
  distinct source, stopping as soon as its last asked target is settled.
  Repeated pairs (one hidden test asks 50,000 queries over 25 pairs) are
  answered once; `s == t` is answered `0` with no search.
- **Packed Dijkstra.** Adjacency entries are single ints
  (`target << 40 | weight`), heap entries are single ints
  (`distance << 15 | node`), and distances live in an `array('q')` — a
  fresh one per source is a C-speed memset, cheaper than resetting a
  reused list across hundreds of sources, and int64 holds every possible
  answer plus the INF sentinel. Self-loops are dropped at build time
  (they can never shorten a path). One heap entry is held in a register
  ("pending") instead of being pushed; each round settles
  min(pending, heap top), preserving Dijkstra order while making
  chain-like graphs run with almost no heap operations.
- **Dial for tiny weights.** When every weight is <= 64 (the many-ties
  test: weights 0/1/2 plus a few shortcuts), Dial's circular-bucket
  algorithm replaces the heap — pending distances always lie in
  `[d, d + max_weight]`, so `max_weight + 1` buckets suffice.
- `os._exit(0)` after the single unbuffered write skips interpreter
  teardown, which is part of the timed run.

## Verification

- All four kit examples (`ex1-brief`, `ex2-edges`, `ex3-single`,
  `p1-practice`) match the reference outputs exactly, including answers
  of 10^9+1, 2^31, 10^12 and 2x10^13 in the edge example.
- Fuzzed against a naive per-query Dijkstra on random graphs with
  zero-weight edges and cycles, self-loops, parallel edges, weights up to
  10^12, empty edge sets, and both algorithm paths forced (heap and Dial
  with max weights 2 and 64): all answers match.
- Synthetic hidden-test shapes run correctly: 20,000-node chain with
  10^11-10^12 weights and dearer shortcuts (10,001 queries, 3 sources),
  many-ties graph (12,345 nodes, 35,249 edges, weights 0-2 plus
  shortcuts to 64, via Dial).

## Measured time

Local machine, Python 3.12, CPU time of the whole process (interpreter
start included), minimum of 15 runs: **~111 ms on the kit practice test**
(13,003 nodes, 27,207 edges, 10,000 queries, 3 sources), of which ~25 ms
is bare interpreter startup on this machine; ~111 ms on the synthetic
20,000-node chain test. The grader runs Python 3.13.
