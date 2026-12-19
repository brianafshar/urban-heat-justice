# agent.md — fixed project rules

## Project
Urban Cooling Inequality (Phoenix case study) for the I-GUIDE Spatial AI Challenge 2027. Plan: `docs/` + project plan file (Urban_Cooling_Inequality_Project_Plan_FA.md).

## General rules
- Before starting: run `git status` and `git diff`; check state against `handoff.md` and `tasks.md`.
- Work on your own branch (`Atena`, `dorsa`, `nahal`), never directly on `main`. New work = new branch/commits on the owner's branch.
- Commit and push at every important milestone, in small pieces.
- Keep `handoff.md` (current state, decisions, failed approaches) and `tasks.md` up to date as part of every milestone.
- Claims about the challenge/platform need a source link; separate confirmed facts from unknowns. Do not guess.
- Wording: say "potential heat exposure", "potential cooling access", "spatial mismatch"; do not claim causal effects or health outcomes.

## Constraints from the challenge
- CPU-first design (GPU only via ACCESS for US-affiliated institutions).
- Final Notebook must run top-to-bottom on the I-GUIDE Platform; pin package versions.
- No private/proprietary data; respect licenses.

## Do not
- Commit raw data, large rasters, tokens, keys, or `.env` files.
- Change the folder structure or `config/` schema without updating `docs/` and `handoff.md`.
- Rewrite other members' branches.

## How to run tests
`pytest tests/` (no tests yet).
