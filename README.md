# Rubik's Cube solver — make.fun rubiks-cube-solver-01-run-20261206

A two-stage driver over the Kociemba two-phase solver shipped in the
competition kit. The house baseline takes the *first* solution of at most
22 moves; this entry keeps searching within a fixed node budget and keeps
the shortest solution it finds, while always keeping the first solution as
a fallback so no cube is ever left unanswered.

## How it works

Per cube, `main.ts` does two deterministic, node-counted searches:

1. **First solution** (`first: true`, max 22 moves) — the baseline's
   answer, kept as the fallback.
2. **Improvement search** (same solver, `first` off, 20,000,000 search
   nodes) — keeps the shortest solution within 22 moves it finds.

The shorter of the two is written to `/output/<id>/solution.txt`.
Budgets count search nodes, never the clock, so two runs of the program
write identical bytes.

## Measured on the kit's practice set

| entry | practice score |
|---|---|
| house baseline two-phase 1.0.0 (first solution only) | 585,405 |
| this entry (20M nodes/cube) | **667,388** |

Wall time for 10 cubes on this machine: ~12 s of the 60 s budget.
40M nodes/cube scored the same on the practice set, so 20M is the
tested operating point.

## Files

- `main.ts` — this entry's own work: the two-stage driver and budgeting.
- `cube.mjs`, `twophase.mjs` — the solver from the competition kit
  (make.fun's two-phase 1.0.0: Herbert Kociemba's two-phase algorithm as
  cubejs 1.3.2 implements it, MIT). See `LICENSE` and `NOTICE`.

## License

MIT. See `LICENSE`.
