# handoff.md — live state

_Last updated: 2026-12-19 (lead review)_

## State
- Repo scaffold created on `main` (empty folders with `.gitkeep`, README, agent.md, tasks.md, config templates, requirements/environment placeholders).
- Branches: `Atena`, `dorsa`, `nahal` (agent.md previously listed ali/darsa; corrected).
- Amir's Week 1 deliverables (done by Ali since Amir is unavailable) are merged to `main` via PR #1 (from branch `Atena`) in `reports/Amir_Week1/`.

## Decisions
- Folder structure per `reports/Amir_Week1/github_structure.md` (adds `config/`, `reports/`, agent/handoff/tasks files).
- CPU-first design; heavy data download outside the final notebook.
- Code license not chosen yet.

## Checked
- Challenge page + FAQ read (dates, deliverables, evaluation, compute).
- Platform JupyterHub itself NOT inspected (no access); release notes read.

## Did not work / unknown
- platform.i-guide.io homepage returned only metadata (no readable content).
- Unknown: Python version, RAM/CPU/time limits, storage, outbound internet, dataset size cap, `geoai` kernel package list.

## Next
Send questions to help@i-guide.io; verify member access; test imports in `geoai` kernel; start abstract.

## Lead review log
- 2026-12-19: PR #1 (Atena, Amir Week 1) reviewed vs task file + Phase 1 roadmap: 6/6 deliverables present (workflow as Mermaid .mmd), unknowns separated, sources linked, no secrets. Merged. NOT independently verified by lead: I-GUIDE dates/score weights, Release Notes v0.11 country-restriction claim (official pages not reachable from lead's tools) -> Atena/Amir to re-confirm.
- Pending: dorsa and nahal branches have no commits beyond main yet.
