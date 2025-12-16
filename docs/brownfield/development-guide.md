# Agent Lightning - Development Guide

## Prerequisites

- **Python**: ≥3.10 (3.12 recommended)
- **uv**: ≥0.9.9 (Python package manager)
- **Git**: For version control
- **Optional**: CUDA toolkit for GPU training

## Environment Setup

### 1. Clone the Repository

```bash
git clone https://github.com/microsoft/agent-lightning.git
cd agent-lightning
```

### 2. Install uv (if not installed)

```bash
# On macOS/Linux
curl -LsSf https://astral.sh/uv/install.sh | sh

# On Windows
powershell -c "irm https://astral.sh/uv/install.ps1 | iex"
```

### 3. Create Development Environment

```bash
# Install development dependencies
uv sync --group dev

# For GPU training (requires CUDA)
uv sync --group dev --group torch-gpu-stable

# For specific features
uv sync --group dev --group langchain  # LangChain support
uv sync --group dev --group autogen    # AutoGen support
uv sync --group dev --group trl        # TRL/Unsloth support
```

### 4. Verify Installation

```bash
# Run quick test
uv run --no-sync pytest tests/ -v -k "not gpu and not mongo" --maxfail=3

# Check types
uv run --no-sync pyright
```

## Build Commands

| Command | Description |
|---------|-------------|
| `uv sync --group dev` | Install dev dependencies |
| `uv run --no-sync pytest -v` | Run full test suite |
| `uv run --no-sync pyright` | Static type checking |
| `uv run --no-sync pre-commit run --all-files` | Run formatters/linters |
| `uv run --no-sync mkdocs build --strict` | Build documentation |
| `uv run --no-sync mkdocs serve` | Serve docs locally |

## Testing

### Running Tests

```bash
# All tests
uv run --no-sync pytest -v

# Specific test file
uv run --no-sync pytest tests/store/test_memory.py -v

# By marker
uv run --no-sync pytest -m "not gpu and not mongo" -v

# With coverage
uv run --no-sync pytest --cov=agentlightning --cov-report=html
```

### Test Markers

| Marker | Description |
|--------|-------------|
| `openai` | Requires OpenAI API key |
| `gpu` | Requires GPU |
| `agentops` | Requires AgentOps |
| `weave` | Requires Weave |
| `llmproxy` | Requires LiteLLM |
| `mongo` | Requires MongoDB |
| `store` | Store module tests |
| `prometheus` | Requires Prometheus |

### Writing Tests

Tests mirror the source structure in `tests/`:

```python
# tests/store/test_memory.py
import pytest
from agentlightning.store import InMemoryLightningStore

@pytest.mark.store
@pytest.mark.asyncio
async def test_start_rollout():
    store = InMemoryLightningStore()
    rollout = await store.start_rollout(input={"task": "test"})
    assert rollout.status == "preparing"
    assert rollout.attempt is not None
```

## Code Style

### Formatting

- **Black**: Code formatter (line length 120)
- **isort**: Import sorting (black profile)
- **Pyright**: Static type checking

```bash
# Run all formatters
uv run --no-sync pre-commit run --all-files --show-diff-on-failure
```

### Naming Conventions

| Element | Convention | Example |
|---------|------------|---------|
| Modules | snake_case | `lightning_store.py` |
| Functions | snake_case | `start_rollout()` |
| Variables | snake_case | `rollout_id` |
| Classes | PascalCase | `LightningStore` |
| Constants | UPPER_SNAKE | `DEFAULT_TIMEOUT` |
| Type aliases | PascalCase | `TaskInput` |

### Docstrings

Use Google-style docstrings:

```python
def start_rollout(
    self,
    input: TaskInput,
    mode: RolloutMode | None = None,
) -> AttemptedRollout:
    """Register a rollout and immediately create its first attempt.

    Args:
        input: Arbitrary task payload supplied by an algorithm.
        mode: Optional semantic mode indicator.

    Returns:
        The fully-populated AttemptedRollout including the just-created attempt.

    Raises:
        ValueError: When resources_id does not exist.
    """
```

### Type Hints

All public APIs must have complete type hints:

```python
from typing import Optional, Sequence

async def query_rollouts(
    self,
    *,
    status_in: Optional[Sequence[RolloutStatus]] = None,
    limit: int = -1,
) -> Sequence[Rollout]:
    ...
```

## Development Workflow

### 1. Create a Feature Branch

```bash
git checkout -b feature/my-new-feature
```

### 2. Make Changes

- Write code following style guidelines
- Add tests for new functionality
- Update documentation as needed

### 3. Run Quality Checks

```bash
# Format code
uv run --no-sync pre-commit run --all-files

# Run tests
uv run --no-sync pytest -v -k "my_test"

# Type check
uv run --no-sync pyright

# Build docs
uv run --no-sync mkdocs build --strict
```

### 4. Commit Changes

```bash
git add .
git commit -m "feat(store): add new query method

Implement query_by_metadata() for filtering rollouts by custom metadata.
This enables more flexible dashboard filtering.

Fixes #123"
```

### 5. Create Pull Request

- Push branch and open PR
- Fill out PR template
- Wait for CI checks
- Address review feedback

## Common Issues

### Permission Denied in Cache

```bash
# Override cache locations
UV_CACHE="$(pwd)/.cache_uv" XDG_CACHE_HOME="$(pwd)/.cache_xdg" uv run --no-sync <command>
```

### Import Errors

```bash
# Ensure dependencies are synced
uv sync --group dev

# Check for missing optional groups
uv sync --group dev --group langchain
```

### Type Errors

```bash
# Run pyright to see all errors
uv run --no-sync pyright

# Check specific file
uv run --no-sync pyright agentlightning/store/base.py
```

## CLI Development

The `agl` CLI entry point is at `agentlightning/cli/__init__.py`:

```python
# Adding a new subcommand
_SUBCOMMANDS: Dict[str, Tuple[str, str]] = {
    "vllm": ("agentlightning.cli.vllm", "Run vLLM with instrumentation."),
    "store": ("agentlightning.cli.store", "Run store server."),
    "mycommand": ("agentlightning.cli.mycommand", "My new command."),
}
```

Create `agentlightning/cli/mycommand.py`:

```python
def main(argv=None):
    # Parse args and execute
    pass
```

## Adding Examples

1. Create directory under `examples/`
2. Include `README.md` with:
   - Description
   - Prerequisites
   - Installation steps
   - Smoke test command
   - Included files section

3. Add CI workflow in `.github/workflows/examples-<name>.yml`
4. Register in badge workflows

## Documentation

### Local Development

```bash
# Serve docs with hot reload
uv run --no-sync mkdocs serve

# Build static site
uv run --no-sync mkdocs build --strict
```

### Adding New Pages

1. Create `.md` file in `docs/`
2. Add to `nav` in `mkdocs.yml`
3. Use MkDocs Material features:
   - Admonitions (`!!! note`)
   - Code tabs
   - Mermaid diagrams

### API Documentation

Use mkdocstrings for auto-generated API docs:

```markdown
::: agentlightning.LightningStore
    options:
      show_source: false
      heading_level: 3
```

## Release Process

1. Update version in `agentlightning/__init__.py`
2. Update `CHANGELOG.md`
3. Create PR and merge to main
4. Tag release: `git tag v0.x.y`
5. Push tag: `git push origin v0.x.y`
6. CI automatically publishes to PyPI

## Useful Resources

- [Contributing Guide](../community/contributing.md)
- [API Reference](../reference/agent.md)
- [Examples Catalog](../how-to/examples-catalog.md)
- [Bird's Eye View](../deep-dive/birds-eye-view.md)
