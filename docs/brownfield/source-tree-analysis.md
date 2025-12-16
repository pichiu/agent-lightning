# Agent Lightning - Source Tree Analysis

## Project Root Structure

```
agent-lightning/
├── agentlightning/          # Core Python library
│   ├── adapter/             # Message adapters for RL triplet conversion
│   ├── algorithm/           # Training algorithms (APO, VERL)
│   │   ├── apo/             # Automatic Prompt Optimization
│   │   └── verl/            # VERL integration for RL training
│   ├── cli/                 # Command-line interface (agl command)
│   ├── emitter/             # Span/event emitters for tracing
│   ├── execution/           # Execution engine (client-server, events)
│   ├── instrumentation/     # Framework integrations (LiteLLM, vLLM, AgentOps)
│   ├── litagent/            # LitAgent decorator and base classes
│   ├── runner/              # Rollout runners
│   ├── store/               # LightningStore implementations
│   │   └── collection/      # Collection-based store backends
│   ├── tracer/              # Tracer implementations (OTEL, AgentOps, Weave)
│   ├── trainer/             # Trainer orchestrator
│   ├── types/               # Pydantic models and type definitions
│   ├── utils/               # Utility functions
│   └── verl/                # VERL daemon and entrypoints
├── tests/                   # Test suite (mirrors agentlightning/ structure)
├── docs/                    # MkDocs documentation
├── examples/                # Runnable example workflows
├── dashboard/               # Web UI dashboard
├── scripts/                 # CI/CD and utility scripts
├── contrib/                 # Community contributions
└── docker/                  # Docker configurations
```

## Core Library Modules (agentlightning/)

### Entry Points

| File | Purpose |
|------|---------|
| `__init__.py` | Package entry point, exports all public APIs |
| `cli/__init__.py` | CLI entry point (`agl` command dispatcher) |
| `server.py` | Legacy HTTP server (deprecated) |
| `client.py` | Legacy HTTP client (deprecated) |

### Store Module (`store/`)

The `LightningStore` is the central coordination hub:

| File | Class | Description |
|------|-------|-------------|
| `base.py` | `LightningStore` | Abstract base class defining the store contract |
| `memory.py` | `InMemoryLightningStore` | In-memory implementation for development |
| `mongo.py` | `MongoLightningStore` | MongoDB-backed production store |
| `sqlite.py` | `SQLiteLightningStore` | SQLite-backed lightweight store |
| `client_server.py` | `LightningStoreClient`, `LightningStoreServer` | Client-server architecture |
| `threading.py` | `LightningStoreThreaded` | Thread-safe wrapper |
| `collection_based.py` | `CollectionBasedLightningStore` | Abstract collection-based store |

### Tracer Module (`tracer/`)

Tracers capture execution spans:

| File | Class | Description |
|------|-------|-------------|
| `base.py` | `Tracer` | Abstract tracer interface |
| `otel.py` | `OtelTracer` | OpenTelemetry-based tracer |
| `agentops.py` | `AgentOpsTracer` | AgentOps integration |
| `weave.py` | `WeaveTracer` | Weights & Biases Weave integration |
| `dummy.py` | `DummyTracer` | No-op tracer for testing |

### Algorithm Module (`algorithm/`)

Training algorithms for agent optimization:

| File | Class | Description |
|------|-------|-------------|
| `base.py` | `Algorithm` | Abstract algorithm interface |
| `fast.py` | `FastAlgorithm`, `Baseline` | Quick algorithm implementations |
| `decorator.py` | `algo` | Algorithm decorator factory |
| `apo/apo.py` | `APO` | Automatic Prompt Optimization |
| `verl/interface.py` | `VERL` | VERL RL training interface |

### Runner Module (`runner/`)

Runners execute rollouts:

| File | Class | Description |
|------|-------|-------------|
| `base.py` | `Runner` | Abstract runner interface |
| `agent.py` | `LitAgentRunner` | Runner for LitAgent-decorated functions |
| `legacy.py` | `LegacyAgentRunner` | Backward-compatible runner |

### Trainer Module (`trainer/`)

Orchestrates the training loop:

| File | Class | Description |
|------|-------|-------------|
| `trainer.py` | `Trainer` | Main training orchestrator |
| `init_utils.py` | `build_component` | Component factory utilities |
| `registry.py` | - | Algorithm/component registry |

### Types Module (`types/`)

Pydantic models and type definitions:

| File | Key Types | Description |
|------|-----------|-------------|
| `core.py` | `Rollout`, `Attempt`, `Worker`, `Triplet` | Core data models |
| `tracer.py` | `Span`, `SpanCoreFields`, `Attributes` | Tracing types |
| `resources.py` | `NamedResources`, `ResourcesUpdate` | Resource management types |

### CLI Module (`cli/`)

Command-line interface:

| Subcommand | File | Description |
|------------|------|-------------|
| `agl vllm` | `vllm.py` | vLLM with Agent Lightning instrumentation |
| `agl store` | `store.py` | Run LightningStore server |
| `agl prometheus` | `prometheus.py` | Prometheus metrics server |

## Test Structure (tests/)

Tests mirror the source structure:

```
tests/
├── adapter/           # Adapter tests
├── algorithm/         # Algorithm tests
├── benchmark/         # Performance benchmarks
├── common/            # Shared test utilities
├── emitter/           # Emitter tests
├── execution/         # Execution engine tests
├── instrumentation/   # Integration tests
├── litagent/          # LitAgent tests
├── llm_proxy/         # LLM proxy tests
├── runner/            # Runner tests
├── store/             # Store implementation tests
├── tracer/            # Tracer tests
├── trainer/           # Trainer tests
├── types/             # Type tests
└── utils/             # Utility tests
```

## Examples Directory (examples/)

| Example | Description |
|---------|-------------|
| `apo/` | Automatic Prompt Optimization demo |
| `spider/` | SQL agent training with Spider dataset |
| `tinker/` | Tinker integration example |
| `azure/` | Azure OpenAI fine-tuning |
| `chartqa/` | ChartQA multimodal example |
| `calc_x/` | Calculator agent example |
| `minimal/` | Minimal getting-started example |
| `claude_code/` | Claude Code integration |
| `rag/` | RAG (Retrieval-Augmented Generation) |
| `unsloth/` | Unsloth SFT example |

## CI/CD Configuration (.github/workflows/)

| Workflow | Purpose |
|----------|---------|
| `tests.yml` | CPU-only test suite |
| `tests-full.yml` | Full test suite with GPU |
| `docs.yml` | Documentation build and deploy |
| `pypi-release.yml` | PyPI package release |
| `pypi-nightly.yml` | Nightly build to Test PyPI |
| `dashboard.yml` | Dashboard UI tests |
| `examples-*.yml` | Per-example integration tests |
| `badge-*.yml` | Status badge generators |

## Key Integration Points

1. **LLM Proxy Layer**: `llm_proxy.py` provides transparent LLM request interception
2. **Instrumentation**: `instrumentation/` hooks into LiteLLM, vLLM, and observability platforms
3. **Store-Tracer Bridge**: Tracers automatically persist spans to LightningStore
4. **Algorithm-Trainer Loop**: Trainer coordinates between algorithms, runners, and store
