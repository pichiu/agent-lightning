# Agent Lightning - Brownfield Project Documentation

> AI-Assisted Development Reference for Agent Lightning

This documentation provides comprehensive technical reference for AI-assisted development on the Agent Lightning codebase. It supplements the [official documentation](../index.md) with implementation details optimized for LLM context.

---

## Project Quick Reference

| Attribute | Value |
|-----------|-------|
| **Type** | Python Library (Monolith) |
| **Language** | Python 3.10+ |
| **Package Manager** | uv (≥0.9.9) |
| **Build System** | Hatchling |
| **Architecture** | Event-driven, modular library |
| **Entry Point** | `agentlightning/__init__.py` |
| **CLI** | `agl` command |

---

## Generated Documentation

### Core Reference

- [Project Overview](./project-overview.md) - Executive summary, tech stack, quick reference
- [Architecture](./architecture.md) - System design, components, data flow, extension points
- [Source Tree Analysis](./source-tree-analysis.md) - Directory structure, module breakdown

### Development

- [Development Guide](./development-guide.md) - Setup, testing, code style, workflow

---

## Existing Documentation

### Official Docs (docs/)

| Category | Documents |
|----------|-----------|
| **Quickstart** | [Installation](../tutorials/installation.md), [Train First Agent](../how-to/train-first-agent.md), [Write First Algorithm](../how-to/write-first-algorithm.md) |
| **How-To** | [Examples Catalog](../how-to/examples-catalog.md), [Train SQL Agent](../how-to/train-sql-agent.md), [Unsloth SFT](../how-to/unsloth-sft.md) |
| **Deep Dive** | [Bird's Eye View](../deep-dive/birds-eye-view.md), [Store](../deep-dive/store.md), [Serving LLM](../deep-dive/serving-llm.md) |
| **Algorithm Zoo** | [Overview](../algorithm-zoo/index.md), [APO](../algorithm-zoo/apo.md), [VERL](../algorithm-zoo/verl.md) |
| **API Reference** | [Agent](../reference/agent.md), [Store](../reference/store.md), [Trainer](../reference/trainer.md), [CLI](../reference/cli.md) |
| **Community** | [Contributing](../community/contributing.md), [Maintainers](../community/maintainers.md) |

### Example READMEs

| Example | Path |
|---------|------|
| APO | `examples/apo/README.md` |
| Spider (SQL) | `examples/spider/README.md` |
| Tinker | `examples/tinker/README.md` |
| Minimal | `examples/minimal/README.md` |
| Claude Code | `examples/claude_code/README.md` |
| RAG | `examples/rag/README.md` |
| Unsloth | `examples/unsloth/README.md` |

---

## AI Development Guidelines

### When Adding Features

1. **Understand the architecture** - Read [Architecture](./architecture.md) first
2. **Follow patterns** - Check existing implementations in the relevant module
3. **Add tests** - Mirror source structure in `tests/`
4. **Update docs** - Add docstrings and update relevant `.md` files
5. **Run checks** - `uv run --no-sync pytest && uv run --no-sync pyright`

### Key Extension Points

| Extension | Base Class | Location |
|-----------|------------|----------|
| Store backend | `LightningStore` | `agentlightning/store/base.py` |
| Tracer | `Tracer` | `agentlightning/tracer/base.py` |
| Algorithm | `Algorithm` | `agentlightning/algorithm/base.py` |
| Runner | `Runner` | `agentlightning/runner/base.py` |
| Hook | `Hook` | `agentlightning/types/core.py` |

### Critical Files for Context

For most tasks, these files provide essential context:

```
agentlightning/__init__.py          # Public API exports
agentlightning/types/core.py        # Core data models
agentlightning/store/base.py        # Store contract
agentlightning/tracer/base.py       # Tracer interface
agentlightning/algorithm/base.py    # Algorithm interface
pyproject.toml                      # Dependencies
```

### Common Patterns

**Adding a span emitter:**
```python
# See agentlightning/emitter/reward.py as template
def emit_custom(value: Any, propagate: bool = True) -> SpanCreationRequest:
    request = SpanCreationRequest(name="custom", attributes={"value": value})
    if propagate:
        tracer = get_active_tracer()
        if tracer:
            tracer.create_span(**request.model_dump())
    return request
```

**Adding a store method:**
```python
# All store methods are async
async def custom_query(self, filter: str) -> Sequence[Rollout]:
    # Implement in base.py as abstract, then in each implementation
    raise NotImplementedError()
```

---

## Getting Started

### For New Contributors

1. Read [Development Guide](./development-guide.md)
2. Set up environment: `uv sync --group dev`
3. Run tests: `uv run --no-sync pytest -v -k "not gpu"`
4. Pick an issue and create a branch

### For Feature Development

1. Read [Architecture](./architecture.md)
2. Identify relevant modules in [Source Tree](./source-tree-analysis.md)
3. Check existing patterns in the codebase
4. Implement, test, document

### For Bug Fixes

1. Reproduce the issue
2. Write a failing test
3. Fix the code
4. Verify test passes

---

## Scan Metadata

| Field | Value |
|-------|-------|
| **Scan Date** | 2025-12-16 |
| **Scan Level** | Deep |
| **Workflow Mode** | Full Rescan |
| **Project Type** | Library |

---

*Generated by BMAD Document Project Workflow v1.2.0*
