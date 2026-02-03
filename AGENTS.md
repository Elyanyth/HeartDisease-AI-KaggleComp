# AGENTS.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## Project overview

- This repository currently consists of a single Jupyter notebook: `Project.ipynb` in the repo root.
- There are no standalone Python modules, package metadata (`pyproject.toml`, `setup.cfg`, etc.), tests, or CI configuration checked in yet.
- The repository name (`HeartDiseaseAI`) suggests this notebook is used for experiments or modeling related to heart-disease prediction, but all logic is currently embedded directly in the notebook.

## Development & execution

Because there is no conventional Python package or test setup, the main development workflow is notebook-driven.

### Environment

- Use a Python 3 environment (e.g., conda or `venv`) that has Jupyter installed.
- Install any required libraries from within the notebook (e.g., via `pip install` in notebook cells) or by maintaining a separate `requirements.txt` in the future.

### Running the notebook

From the repository root (`HeartDiseaseAI` directory):

- Launch Jupyter Notebook:
  - `jupyter notebook Project.ipynb`
- Or launch JupyterLab and open the notebook from the UI:
  - `jupyter lab`

All current functionality (data loading, preprocessing, modeling, evaluation, plotting, etc.) is expected to be executed by running cells within `Project.ipynb`.

### Build, lint, and tests

- There is currently **no configured build, lint, or test command** in this repository:
  - No `tests/` directory or test files.
  - No configuration for `pytest`, `unittest`, `flake8`, `ruff`, `black`, or similar tools.
- If you introduce tests or linters in the future, document the exact commands here (for example, how to run the full suite vs. a single test file or test).

## High-level architecture

Given the current state, the architecture is notebook-centric:

- **Single entry point**: `Project.ipynb` is the only source of logic and the primary place where data processing and modeling steps occur.
- **Tight coupling of steps**: Data ingestion, feature engineering, model training, evaluation, and visualization (if present) are likely interleaved in cells in the same notebook, rather than split into reusable modules.

### Guidance for future structure

When expanding this project beyond the initial notebook, prefer the following structural direction so that future agents can work more effectively:

- **Extract reusable code into modules**
  - Move stable, reusable logic from `Project.ipynb` (e.g., data loading, preprocessing functions, model definitions, metric utilities) into `.py` modules (for example, `data.py`, `models.py`, `training.py`, `metrics.py`).
  - Keep the notebook focused on experimentation, EDA, and orchestrating higher-level workflows using those modules.

- **Introduce a tests layout when ready**
  - When tests are added, create a `tests/` directory mirroring the module structure and configure a single test runner (e.g., `pytest`).
  - Once such a runner exists, update this file with:
    - The command to run the full test suite.
    - How to run a single test file or an individual test (for example, via node IDs if using `pytest`).

- **Optional project layout (for future refactors)**
  - For a more conventional layout, you might eventually organize code as:
    - `src/heart_disease_ai/` (library code extracted from the notebook).
    - `notebooks/` (including `Project.ipynb` and future notebooks).
    - `tests/` (unit/integration tests targeting `src/heart_disease_ai`).
  - If you adopt such a structure, ensure this file is updated with the new layout and key entry points.

At present, agents should assume that all core behavior lives inside `Project.ipynb` and treat that notebook as the authoritative source of logic and documentation until additional structure is introduced.
