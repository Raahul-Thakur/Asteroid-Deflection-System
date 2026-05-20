# Asteroid Deflection System

A single-notebook prototype that simulates an **Earth-crossing asteroid** in a small N-body model (Sun, Earth, Jupiter, asteroid) with [**REBOUND**](https://rebound.readthedocs.io/), then **searches for a simple deflection “mission”** (impulse direction and timing) that improves a risk–distance objective over a fixed evaluation horizon.

This is a **teaching / exploration** project, not a mission-design or planetary-defense tool.

## What’s inside

- **`Asteroid_Deflection_System.ipynb`** — installs dependencies (first cell), imports `rebound`, `astropy`, `numpy`, and `matplotlib`, then runs the full workflow in one main code cell:
  - Builds a simulation in REBOUND’s canonical units (AU, yr, M☉).
  - Uses approximate Keplerian elements for Earth and Jupiter (not JPL ephemerides).
  - Auto-tunes asteroid orbital phase so a **close approach to Earth** occurs within the evaluation window.
  - **Baseline** trajectory with no deflection impulse.
  - **Random search** over mission parameters (default **200 trials**) to maximize minimum Earth–asteroid separation while penalizing cost and a collision-risk proxy.
  - Optional **matplotlib** plots comparing baseline vs optimized outcomes.

## Requirements

- Python **3.9+** (3.10+ recommended)
- [**Jupyter**](https://jupyter.org/) or **VS Code / Cursor** with a Jupyter kernel

Python packages (also installed in the notebook’s first cell):

- `rebound`
- `astropy`
- `numpy`
- `matplotlib`

## How to run

1. Clone or download this folder.
2. Open `Asteroid_Deflection_System.ipynb` in Jupyter, VS Code, or Cursor.
3. Run all cells from top to bottom.

The first cell runs `pip install` quietly; on a fresh environment you may prefer creating a venv and installing once:

```bash
python -m venv .venv
.venv\Scripts\activate
pip install rebound astropy numpy matplotlib jupyter
```

Then you can remove or skip the `!pip` cell if everything is already installed.

## Tuning the model

Key knobs live in the main code cell (dataclass / config-style defaults), including:

- **`eval_years`** — horizon for integrating and scoring trajectories (default **10** years).
- **`n_trials`** — random-search budget (default **200**).
- Asteroid elements, masses, and impulse / optimization bounds.

Adjust these, re-run the notebook, and compare plots and printed diagnostics.

## Important caveats

The notebook’s markdown cell spells this out in detail. In short:

1. **“MOID-like” metric** — The code uses the **minimum Earth–asteroid separation along integrated trajectories** over a window, not the formal minimum orbit intersection distance between two Keplerian orbits.
2. **Risk is a proxy** — This is **not** a formal impact probability; real analyses use uncertainty propagation, b-plane geometry, and specialized impact models.
3. **Ephemerides** — Earth and Jupiter are **approximate**; serious work should use **Horizons / SPICE** (and often more bodies).
4. **Impulse geometry** — Deflection direction is treated as **freely choosable**; real missions are limited by launch, approach, and Δv constraints.
5. **Optimizer** — Baseline **random search**; the notes suggest Bayesian optimization, CMA-ES, or RL as natural upgrades.

## Repository layout

| Path | Description |
|------|-------------|
| `Asteroid_Deflection_System.ipynb` | Full simulation + optimization workflow |
| `README.md` | This file |

## License

No license file is included. Add one (e.g. MIT) if you plan to share or reuse the project publicly.
