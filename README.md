# HarmoniQ

**Energy planning simulator for Québec.** Build your own generation mix on an interactive map of the province, run a simulation for 2035 or 2050, and compare costs, CO₂ emissions and hour-by-hour supply against demand.

<p align="center">
  <img src="./docs/images/page_simulation.png" width="800" alt="HarmoniQ simulation page: interactive map of Québec with energy infrastructure"/>
</p>

Built as a team project at Polytechnique Montréal. Fork of [HarmoniQPolyMtl/HarmoniQ](https://github.com/HarmoniQPolyMtl/HarmoniQ).

## Features

- **Interactive map** of Québec showing energy infrastructure: hydro dams, wind farms, solar plants, thermal and nuclear
- **Scenario building**: pick a horizon (2035 or 2050), then choose and customize a group of infrastructures
- **Map layers**: protected areas, transmission grid, wind map
- **Simulation engine** with one module per source: wind, hydro, solar, storage, thermal and transmission
- **Results dashboard**: OPEX vs CAPEX, CO₂ emissions per source, hourly production vs demand, most productive and most cost-effective sites, CSV export
- **Guided tutorial** built into the simulation page

<p align="center">
  <img src="./docs/images/page_resultats.png" width="800" alt="HarmoniQ results dashboard with cost, emissions and production charts"/>
</p>

## Tech stack

| Layer | Technologies |
|---|---|
| Simulation & API | Python 3.8–3.11, packaged with `pyproject.toml` |
| Data | PostgreSQL (default) or SQLite |
| Web client | Interactive map and dashboard in `client/` |
| Quality | `pytest` / `unittest`, GitHub Actions, Docker Compose |

## Quick start

```bash
git clone https://github.com/JohnNakoul/HarmoniQ.git
cd HarmoniQ/harmoniQ
python -m venv venv && source venv/bin/activate   # Windows: .\venv\Scripts\activate

pip install -e .[dev]     # install the package and dev tools
load-db                   # download the database (PostgreSQL by default, --sqlite for SQLite)
init-db -p                # create the schema and load reference data
launch-app --debug        # start server + client, then open http://localhost:5000
```

## Project layout

```
harmoniq/modules/   one module per energy source (eolienne, hydro, solaire, stockage, thermique, transmission)
harmoniq/utils/     shared helpers
harmoniq/db/        database and loading scripts
client/             web interface (map + dashboard)
tests/              unit and integration tests
docs/images/        screenshots
```

## Documentation (French)

- [Installation guide](GUIDE_INSTALLATION.md)
- [User guide](GUIDE_UTILISATEUR.md)
- [Developer guide](GUIDE_DEVELOPPEUR.md)
- [Scripts](SCRIPTS.md) · [Contributing](CONTRIBUTING.md)

---
Python · PostgreSQL · energy modelling · simulation · data visualization
