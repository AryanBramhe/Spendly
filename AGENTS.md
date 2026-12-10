# Repository Guidelines

## Project Structure & Module Organization

This repository is a small Flask expense-tracker starter. `app.py` defines the Flask app and routes; `database/` is for SQLite setup and access (`db.py`); `templates/` contains Jinja pages; and `static/css/` and `static/js/` hold browser styles and behavior. There is no test directory yet. Keep new server-side modules in a focused package and place matching page assets under `static/`.

## Build, Test, and Development Commands

Use the project virtual environment and install the pinned dependencies:

```sh
. .venv/bin/activate
pip install -r requirements.txt
```

Run the development server with `python app.py` (Flask debug mode, port 5001), then visit `http://127.0.0.1:5001/`. Run the test suite with `pytest`; `pytest` and `pytest-flask` are included, though tests have not been added yet. No separate build or lint command is configured.

## Coding Style & Naming Conventions

Follow the existing Python style: four-space indentation, `snake_case` functions and modules, and descriptive route handlers. Keep Flask routes and database operations explicit and small. Use lowercase names for static files (for example, `static/js/main.js`) and conventional Jinja template names (for example, `templates/login.html`). Avoid adding dependencies unless the standard library or existing Flask stack is insufficient.

## Testing Guidelines

Add tests in a top-level `tests/` directory, using `test_*.py` filenames and `test_*` function names so pytest discovers them. Cover route responses and database behavior, including setup and persistence where relevant. Run `pytest` before submitting changes; do not claim coverage requirements because none are currently configured.

## Commit & Pull Request Guidelines

The available Git history contains only `initial commit`, so no established commit convention can be inferred. Use short, imperative commit subjects that describe one change (for example, `Add expense form route`). Pull requests should explain the behavior changed, note database or configuration effects, link related issues when applicable, and include screenshots for visible template or style changes. Record the commands used to verify the change.

## Security & Configuration

Keep secrets and local environment files out of version control. Use parameterized SQL for database queries, and avoid exposing debug mode outside local development.
