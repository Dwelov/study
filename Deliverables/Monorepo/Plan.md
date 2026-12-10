In production Agentic AI systems, untyped tool payloads and unpinned dependencies cause silent runtime crashes. This deliverable proves you can enforce **reproducible builds**, **strict static typing**, and **automated commit gates** before code ever reaches CI.

---

### Target Monorepo Structure

Build a `uv` workspace that separates reusable agent primitives (`packages/agent-core`) from app entrypoints and tests:

```text
agentic-prod-repo/
├── pyproject.toml           # Root workspace + ruff, mypy, pytest config
├── uv.lock                  # Deterministic dependency lockfile
├── .pre-commit-config.yaml  # Linting, typing, and commit-msg enforcement
├── packages/
│   └── agent-core/          # Shared state machines, schemas, tool contracts
│       ├── pyproject.toml
│       └── src/agent_core/__init__.py
└── tests/
    └── test_smoke.py

```

---

### Step-by-Step Build Guide

#### 1. Initialize the Git Repo and `uv` Workspace

Run these commands in your terminal to scaffold the root workspace and your first internal package:

```bash
mkdir agentic-prod-repo && cd agentic-prod-repo
git init
uv init --bare
mkdir -p packages tests
uv init --lib packages/agent-core

```

#### 2. Configure Root `pyproject.toml`

Replace the root `pyproject.toml` with workspace wiring and strict rules for **Ruff**, **Mypy**, and **Pytest**:

```toml
[project]
name = "agentic-prod-repo"
version = "0.1.0"
requires-python = ">=3.11"
dependencies = ["agent-core"]

[tool.uv.workspace]
members = ["packages/*"]

[tool.uv.sources]
agent-core = { workspace = true }

[dependency-groups]
dev = [
    "mypy>=1.13.0",
    "pre-commit>=4.0.0",
    "pytest>=8.3.0",
    "ruff>=0.8.0",
]

[tool.ruff]
line-length = 88
target-version = "py311"

[tool.ruff.lint]
select = ["E", "F", "I", "UP", "B", "SIM"]

[tool.mypy]
python_version = "3.11"
strict = true
mypy_path = ["packages/agent-core/src"]

[tool.pytest.ini_options]
testpaths = ["tests"]

```

Generate the virtual environment and lockfile:

```bash
uv sync

```

#### 3. Add a Typed Guardrail Function and Smoke Test

Give `mypy` and `pytest` real typed code to verify.

**`packages/agent-core/src/agent_core/__init__.py`:**

```python
def validate_step_budget(current_step: int, max_steps: int) -> bool:
    if max_steps <= 0:
        raise ValueError("max_steps must be positive")
    return current_step < max_steps

```

**`tests/test_smoke.py`:**

```python
import pytest
from agent_core import validate_step_budget


def test_validate_step_budget() -> None:
    assert validate_step_budget(0, 5) is True
    assert validate_step_budget(5, 5) is False
    with pytest.raises(ValueError):
        validate_step_budget(0, 0)

```

#### 4. Configure Pre-Commit & Conventional Commits

Create `.pre-commit-config.yaml` in the root folder. Note that `mypy` runs via local `uv run` so it sees your installed workspace packages:

```yaml
repos:
  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.8.4
    hooks:
      - id: ruff
        args: [--fix]
      - id: ruff-format

  - repo: local
    hooks:
      - id: mypy
        name: mypy
        entry: uv run mypy packages tests
        language: system
        types: [python]
        pass_filenames: false

  - repo: https://github.com/compilerla/conventional-pre-commit
    rev: v3.6.0
    hooks:
      - id: conventional-pre-commit
        stages: [commit-msg]

```

Install **both** hook stages (`pre-commit` for code checks and `commit-msg` for commit format—forgetting `--hook-type commit-msg` is the most common mistake):

```bash
uv run pre-commit install --hook-type pre-commit --hook-type commit-msg

```

#### 5. Verify the Gate (Prove It Breaks Bad Code)

Create a `.gitignore` (ignoring `.venv/`, `__pycache__/`, `.mypy_cache/`, `.pytest_cache/`, `.ruff_cache/`), then test that your enforcement actually blocks bad commits:

```bash
uv run pytest
git add .

# 1. Must FAIL (violates conventional commits)
git commit -m "setup repo"

# 2. Must PASS
git commit -m "chore: initialize uv workspace with strict ruff, mypy, and pre-commit"

```

---

### Readiness Check (How to Get `APPROVED`)

Once you build this locally, paste the terminal output of these two commands:

```bash
uv run pre-commit run --all-files && uv run pytest
git log -1 --oneline

```

I will grade your setup against four production criteria—**lockfile reproducibility**, **strict `mypy` enforcement**, **hook stage coverage**, and **conventional commit compliance**—before clearing you for the next module.