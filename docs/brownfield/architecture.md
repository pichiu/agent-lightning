# Agent Lightning - Architecture Documentation

## Executive Summary

Agent Lightning is a Python library for training AI agents using reinforcement learning, automatic prompt optimization, and supervised fine-tuning. It provides a framework-agnostic approach that works with any agent framework (LangChain, OpenAI Agent SDK, AutoGen, CrewAI, etc.) with minimal code changes.

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────────────┐
│                           User Agent Code                                │
│  (LangChain, AutoGen, CrewAI, OpenAI Agents, or plain Python)          │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                           LitAgent Decorator                             │
│  @agl.agent() wraps user code, enabling tracing and optimization        │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                    ┌───────────────┼───────────────┐
                    ▼               ▼               ▼
            ┌───────────┐   ┌───────────┐   ┌───────────┐
            │  Tracer   │   │  Emitter  │   │   Runner  │
            │ (OTEL/AO) │   │ (Spans)   │   │ (Execute) │
            └─────┬─────┘   └─────┬─────┘   └─────┬─────┘
                  │               │               │
                  └───────────────┼───────────────┘
                                  ▼
            ┌─────────────────────────────────────────────┐
            │              LightningStore                  │
            │  (Memory / MongoDB / SQLite / Client-Server) │
            │                                              │
            │  • Rollout lifecycle management              │
            │  • Attempt tracking & retry logic            │
            │  • Span/trace persistence                    │
            │  • Resource versioning                       │
            └──────────────────────┬──────────────────────┘
                                   │
                                   ▼
            ┌─────────────────────────────────────────────┐
            │                 Trainer                      │
            │  Orchestrates the training loop              │
            └──────────────────────┬──────────────────────┘
                                   │
                    ┌──────────────┴──────────────┐
                    ▼                             ▼
            ┌───────────────┐             ┌───────────────┐
            │   Algorithm   │             │  LLM Backend  │
            │ (APO / VERL)  │             │ (vLLM/OpenAI) │
            └───────────────┘             └───────────────┘
```

## Core Components

### 1. LightningStore

The central coordination hub that manages all training state.

**Responsibilities:**
- Rollout lifecycle: `queuing` → `preparing` → `running` → `succeeded/failed`
- Attempt tracking with retry support
- Span ingestion from tracers
- Resource versioning (prompts, checkpoints, model weights)

**Implementations:**
- `InMemoryLightningStore`: Development/testing
- `MongoLightningStore`: Production with MongoDB
- `SQLiteLightningStore`: Lightweight local storage
- `LightningStoreClient/Server`: Distributed architecture

**Key Data Models:**

```python
class Rollout(BaseModel):
    rollout_id: str
    input: TaskInput
    status: RolloutStatus  # queuing, preparing, running, succeeded, failed, cancelled
    mode: Optional[RolloutMode]  # train, val, test
    resources_id: Optional[str]
    config: RolloutConfig

class Attempt(BaseModel):
    rollout_id: str
    attempt_id: str
    sequence_id: int
    status: AttemptStatus
    worker_id: Optional[str]

class Span(BaseModel):
    trace_id: str
    span_id: str
    parent_id: Optional[str]
    name: str
    attributes: Dict[str, Any]
    events: List[SpanEvent]
```

### 2. Tracer

Captures execution traces for analysis and training.

**Interface:**
```python
class Tracer:
    async def trace_context(name, store, rollout_id, attempt_id) -> AsyncContextManager
    def get_last_trace() -> List[Span]
    def create_span(name, attributes, timestamp, status) -> SpanCoreFields
```

**Implementations:**
- `OtelTracer`: OpenTelemetry-based (recommended)
- `AgentOpsTracer`: AgentOps platform integration
- `WeaveTracer`: Weights & Biases Weave
- `DummyTracer`: No-op for testing

### 3. Algorithm

Processes collected traces to improve agent behavior.

**Interface:**
```python
class Algorithm:
    def init() -> None
    def run(store: LightningStore) -> None
    def teardown() -> None
```

**Built-in Algorithms:**
- `APO` (Automatic Prompt Optimization): Gradient-based prompt refinement
- `VERL`: Reinforcement learning with vLLM backend
- `Baseline`: Pass-through for evaluation

### 4. Runner

Executes rollouts and manages the agent lifecycle.

**Interface:**
```python
class Runner:
    def init_worker(worker_id, store) -> None
    def run(store: LightningStore) -> None
```

**Implementations:**
- `LitAgentRunner`: For `@agl.agent()` decorated functions
- `LegacyAgentRunner`: Backward compatibility

### 5. Trainer

Orchestrates the complete training loop.

```python
class Trainer:
    def __init__(algorithm, runner, store, tracer)
    def train(dataset, epochs, batch_size) -> None
```

**Training Flow:**
1. Initialize components (algorithm, runner, tracer)
2. Spawn worker processes
3. For each epoch:
   - Enqueue rollouts from dataset
   - Workers execute rollouts via runner
   - Tracers capture spans → store
   - Algorithm reads spans, updates resources
4. Teardown workers and components

### 6. Emitter

Convenience helpers for creating spans during agent execution.

**Key Functions:**
- `emit_reward(value, name)`: Record reward signal
- `emit_message(role, content)`: Log conversation messages
- `emit_annotation(key, value)`: Add metadata
- `emit_exception(error)`: Capture errors

## Data Flow

### Training Data Flow

```
Dataset
   │
   ▼ (enqueue_rollout)
LightningStore
   │
   ▼ (dequeue_rollout)
Runner.run()
   │
   ├── Tracer.trace_context()
   │      │
   │      ▼
   │   Agent.rollout(input)
   │      │
   │      ├── emit_message()
   │      ├── emit_reward()
   │      └── LLM calls (instrumented)
   │
   ▼ (add_span)
LightningStore
   │
   ▼ (query_spans)
Algorithm.run()
   │
   ├── Process trajectories
   ├── Compute gradients/rewards
   └── Update resources
          │
          ▼ (add_resources)
     LightningStore
          │
          ▼ (get_latest_resources)
     Next iteration
```

### Span Hierarchy

```
Root Span (trace_context)
├── Agent Call Span
│   ├── LLM Request Span
│   │   ├── Request attributes
│   │   └── Response attributes
│   ├── Tool Call Span
│   │   └── Tool result
│   └── Message Span (emit_message)
└── Reward Span (emit_reward)
```

## Technology Stack

| Category | Technology | Version | Purpose |
|----------|------------|---------|---------|
| Language | Python | ≥3.10 | Core implementation |
| Package Manager | uv | ≥0.9.9 | Dependency management |
| Web Framework | FastAPI | - | Store server API |
| Validation | Pydantic | ≥2.11 | Data models |
| Tracing | OpenTelemetry | ≥1.35 | Distributed tracing |
| LLM Proxy | LiteLLM | ≥1.74 | Unified LLM interface |
| RL Training | VERL | ≥0.5.0 | Reinforcement learning |
| Deep Learning | PyTorch | ≥2.7.0 | Model training |
| Documentation | MkDocs | - | Static site generation |

## Extension Points

### Adding a New Store Backend

```python
class CustomStore(LightningStore):
    async def start_rollout(self, input, mode, resources_id, config, metadata, worker_id):
        # Implement rollout creation
        pass

    async def add_span(self, span):
        # Implement span persistence
        pass

    # ... implement remaining abstract methods
```

### Adding a New Tracer

```python
class CustomTracer(Tracer):
    def trace_context(self, name, store, rollout_id, attempt_id):
        # Return AsyncContextManager
        pass

    def get_last_trace(self):
        # Return collected spans
        pass
```

### Adding a New Algorithm

```python
@agl.algo
class CustomAlgorithm(Algorithm):
    def run(self, store: LightningStore):
        # Query spans, compute updates
        rollouts = await store.query_rollouts(status_in=["succeeded"])
        for rollout in rollouts:
            spans = await store.query_spans(rollout.rollout_id)
            # Process and learn

        # Update resources
        await store.add_resources({"prompt": new_prompt})
```

## Deployment Patterns

### Single-Process (Development)

```python
trainer = Trainer(
    algorithm=APO(),
    runner=LitAgentRunner(my_agent),
    store=InMemoryLightningStore(),
    tracer=OtelTracer(),
)
trainer.train(dataset, epochs=10)
```

### Distributed (Production)

```
┌─────────────────┐     ┌─────────────────┐
│  Store Server   │◄────│  Algorithm      │
│  (MongoDB)      │     │  Process        │
└────────┬────────┘     └─────────────────┘
         │
    ┌────┴────┬─────────┬─────────┐
    ▼         ▼         ▼         ▼
┌───────┐ ┌───────┐ ┌───────┐ ┌───────┐
│Worker │ │Worker │ │Worker │ │Worker │
│  1    │ │  2    │ │  3    │ │  N    │
└───────┘ └───────┘ └───────┘ └───────┘
```

### With vLLM Backend

```bash
# Start vLLM server with Agent Lightning instrumentation
agl vllm serve <model> --enable-instrumentation

# Run training
python train.py --llm-endpoint http://localhost:8000/v1
```

## Security Considerations

- Store implementations should validate input data
- Use TLS for distributed store communication
- Sanitize user inputs in prompts before optimization
- Implement proper authentication for store servers
- Monitor for prompt injection in APO workflows
