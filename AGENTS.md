# Repository Guidelines

## Project Structure & Modules
- Source: numbered lesson folders like `1-fundamentos/` and `2-chains-e-processamento/`, each with small, runnable Python scripts (e.g., `1-fundamentos/1-hello-world.py`).
- Environment: `.env.example` (template) and `.env` (local secrets, not committed).
- Dependencies: `requirements.txt`. No centralized `main.py`—run scripts directly.

## Setup, Run, and Dev Commands
- Activate venv: `source venv/bin/activate` (Linux/macOS).
- Install deps: `pip install -r requirements.txt`.
- Configure env: `cp .env.example .env` and set keys (e.g., `OPENAI_API_KEY`, `GOOGLE_API_KEY`).
- Run a lesson: `python 1-fundamentos/1-hello-world.py` (adjust path as needed).
- Python: 3.10+ recommended.

## Coding Style & Naming
- Python PEP 8, 4‑space indent, 88‑char lines where practical.
- Naming: `snake_case` for functions/vars, `PascalCase` for classes. Keep lesson filenames prefixed with a number and short hyphenated description (e.g., `3-prompt-template.py`).
- Prefer type hints and short, focused scripts; add minimal docstrings for clarity.

## Testing Guidelines
- No formal tests exist. When adding features, include `pytest` tests under `tests/` using `test_*.py` naming.
- Example run (once `pytest` is added): `pytest -q`.
- For code calling external APIs, mock network calls and read config from `.env` (never hardcode secrets).

## Commit & Pull Request Guidelines
- Use Conventional Commits: `feat:`, `fix:`, `chore:`, etc. Example: `chore: organizar exemplos de fundamentos`.
- PRs: concise description, scope limited to one topic, steps to run your example, and reference related issues. Update `README.MD` or `.env.example` when adding new scripts or env vars.
- Include small screenshots or terminal output when it helps reviewers understand behavior.

## Security & Configuration
- Do not commit `.env` or API keys. Rotate credentials if exposed.
- Prefer environment‑driven configuration; add sensible defaults/fallbacks for offline runs.
