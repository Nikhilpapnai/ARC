
# ARC-AGI-2 Minimal Starter (Neural-Guided Optional, Enumerative Baseline)

This is a compact starter kit for the ARC/ARC-AGI-2 style tasks. It includes:
- A tiny **DSL** of grid operations.
- An **enumerative + beam search** synthesizer to find a program that fits all train examples.
- A simple **evaluation harness** for local testing.

It is intentionally small (education-first) and easy to extend with your own ops, constraints, or neural guidance.

## Contents
- `arc/__init__.py`
- `arc/grid.py` — Grid utilities with numpy
- `arc/ops.py` — Primitive operations (rotate, flip, crop, color-map, repeat, etc.)
- `arc/dsl.py` — Program representation and execution
- `arc/search.py` — Enumerative/beam search synthesizer
- `arc/solver.py` — Per-task solver that tries to synthesize a consistent program
- `arc/utils.py` — I/O for ARC-style JSON tasks
- `examples/sample_task.json` — A toy ARC-like problem
- `run_one.py` — Solve a single JSON task
- `evaluate_folder.py` — Evaluate a folder of tasks

## Quickstart

```bash
# 1) Solve the included toy task
python run_one.py examples/sample_task.json

# 2) Evaluate a folder (replace with ARC-AGI-2 train subset if you have it locally)
python evaluate_folder.py examples
```

## Extending the Solver

- Add new **Ops** in `arc/ops.py`. Keep them pure and small.
- Expand the **DSL** in `arc/dsl.py` to combine ops in richer ways (conditionals, loops, map-reduce over components).
- Improve **search** in `arc/search.py` (neural-guided scoring, constraint propagation, partial eval, anti-unification).

## Notes

- This baseline is *not competitive* yet—it's a scaffold to help you iterate quickly.
- For ARC-AGI-2, focus on **compositionality**, **robust priors**, and **few-shot program induction**.
