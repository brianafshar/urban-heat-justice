# Urban Cooling Inequality (urban-heat-justice)

A transferable GeoAI framework for multi-scale heat exposure, cooling accessibility, and equity-oriented cooling infrastructure optimization.
Case study: **Phoenix, Arizona, USA**. Target: I-GUIDE **Spatial AI Challenge 2027**.

> Status: project scaffold (Week 1). No analysis code yet.

## Idea
Cities have parks, tree canopy, cooling centers and hydration stations, but their distribution does not necessarily match heat exposure and vulnerability. This project (1) audits how spatial aggregation hides fine-scale hot spots, (2) measures walking-network access to cooling resources, and (3) prioritizes interventions to reduce the access gap for high-need populations.

All results describe **potential** heat exposure and **potential** cooling access (not measured air temperature, actual use, or health outcomes).

## Repository layout
See `docs/` and `reports/Amir_Week1/github_structure.md` for details.

| Path | Purpose |
|---|---|
| `config/` | City/year/season/resolution/threshold settings (YAML) |
| `data/` | `raw`, `interim`, `processed` (not tracked, except manifests/small samples) |
| `notebooks/` | Main pipeline notebook + step notebooks |
| `src/` | Reusable code: `data`, `heat`, `accessibility`, `equity`, `optimization` |
| `outputs/` | Figures, maps, tables |
| `docs/` | Methodology, data dictionary, limitations, licenses |
| `reports/` | Weekly team reports |
| `tests/` | Unit tests |

## Team workflow
- Branches: `main` (stable), `ali`, `darsa`, `nahal`. Work on your own branch; merge to `main` after review.
- Project rules for agents: `agent.md`. Current state: `handoff.md`. Tasks: `tasks.md`.

## Challenge constraints (summary)
Notebook must run top-to-bottom on the I-GUIDE Platform (CPU by default, kernel `geoai`), live in a public GitHub repo, and be registered as a Notebook element; the dataset must be registered with README, license (and DOI for new data). Key dates: abstract 2027-01-15, custom kernel request 2027-03-01, runnability check 2027-03-31, final 2027-05-31. See `reports/Amir_Week1/technical_requirements.md`.

## License
Not yet chosen (team decision pending). Data licenses are tracked separately in `docs/data_licenses.md`.
