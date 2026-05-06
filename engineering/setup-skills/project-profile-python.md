# Python Project Profile

Load this only when `docs/agents/project-profile.md` lists a Python scope.

## Detection

- `pyproject.toml`
- `uv.lock`
- `requirements.txt`
- `pytest.ini`, `tox.ini`, `noxfile.py`
- `ruff.toml`, `pyrightconfig.json`

## Command Defaults

Prefer the repo's existing environment manager. Common fallbacks:

- Install: `uv sync` for uv-managed repos; otherwise follow existing docs.
- Test: `pytest`
- Focused test: `pytest path/to/test_file.py::test_name`
- Lint: `ruff check .` if configured.
- Typecheck: `pyright` if configured.

## Testing Guidance

- Prefer `pytest` unless the repo already standardizes on another runner.
- Put reusable logic in importable modules; keep scripts and notebooks thin.
- Use fixtures for real seams and stable test data, not to hide complex setup.
- Mock only system boundaries: network, time, randomness, filesystem, subprocesses, and third-party services.
- Preserve seeds, config files, dataset versions, and artifact provenance for research or ML workflows.
