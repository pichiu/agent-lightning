# Agent Lightning - Project Overview

## Project Identity

| Attribute | Value |
|-----------|-------|
| **Name** | Agent Lightning |
| **Version** | 0.3.0 |
| **Organization** | Microsoft |
| **License** | MIT |
| **Repository** | https://github.com/microsoft/agent-lightning |
| **Documentation** | https://microsoft.github.io/agent-lightning/ |
| **PyPI** | https://pypi.org/project/agentlightning/ |

## Purpose

Agent Lightning is a Python library that enables training AI agents using reinforcement learning (RL), automatic prompt optimization (APO), and supervised fine-tuning (SFT). The key differentiator is its **framework-agnostic** approach - it works with any agent framework with minimal code changes.

## Core Value Propositions

1. **Zero Code Change Integration** - Wrap existing agent code with `@agl.agent()` decorator
2. **Framework Agnostic** - Works with LangChain, OpenAI Agents, AutoGen, CrewAI, or plain Python
3. **Selective Optimization** - Optimize specific agents in multi-agent systems
4. **Multiple Algorithms** - RL, APO, SFT, and custom algorithms

## Technology Stack Summary

| Category | Primary Technologies |
|----------|---------------------|
| **Language** | Python 3.10+ |
| **Package Manager** | uv |
| **Build System** | Hatchling |
| **Web Framework** | FastAPI, Flask |
| **Tracing** | OpenTelemetry |
| **LLM Integration** | LiteLLM, vLLM, OpenAI |
| **Deep Learning** | PyTorch, Transformers |
| **Documentation** | MkDocs Material |
| **Testing** | pytest |

## Repository Structure

```
agent-lightning/
├── agentlightning/     # Core library (16 submodules)
├── tests/              # Comprehensive test suite
├── docs/               # MkDocs documentation
├── examples/           # 10+ runnable examples
├── dashboard/          # Web UI
├── scripts/            # CI/CD automation
├── contrib/            # Community contributions
└── docker/             # Container configs
```

## Key Components

### LightningStore
Central state management for training coordination. Handles rollout lifecycle, attempt tracking, span persistence, and resource versioning.

### Tracer
Captures execution traces for analysis. Supports OpenTelemetry, AgentOps, and Weave backends.

### Algorithm
Processes traces to improve agent behavior. Built-in: APO (prompt optimization), VERL (RL training).

### Runner
Executes agent rollouts. Manages worker lifecycle and trace collection.

### Trainer
Orchestrates the complete training loop across all components.

## Quick Reference

### Installation

```bash
pip install agentlightning
```

### Basic Usage

```python
import agentlightning as agl

@agl.agent()
async def my_agent(task):
    # Your agent logic
    result = await call_llm(task)
    agl.emit_reward(score)
    return result

# Train with APO
trainer = agl.Trainer(
    algorithm=agl.APO(),
    agent=my_agent,
)
trainer.train(dataset)
```

### CLI Commands

```bash
agl vllm serve <model>     # Start vLLM with instrumentation
agl store serve            # Run LightningStore server
agl prometheus serve       # Prometheus metrics endpoint
```

## Integration Points

- **LLM Providers**: OpenAI, Azure OpenAI, Anthropic, local models via vLLM
- **Agent Frameworks**: LangChain, AutoGen, CrewAI, OpenAI Agents SDK
- **Observability**: OpenTelemetry, AgentOps, Weights & Biases Weave
- **Training Backends**: PyTorch, Transformers, VERL, Unsloth

## Community

- [Discord](https://discord.gg/RYk7CdvDR7) - Community discussions
- [GitHub Issues](https://github.com/microsoft/agent-lightning/issues) - Bug reports
- [Contributing Guide](../community/contributing.md) - How to contribute

## Related Projects

- [DeepWerewolf](https://github.com/af-74413592/DeepWerewolf) - Werewolf game agent RL
- [AgentFlow](https://agentflow.stanford.edu/) - Multi-agent framework
- [Youtu-Agent](https://github.com/TencentCloudADP/Youtu-agent) - Scalable RL training

## Citation

```bibtex
@misc{luo2025agentlightningtrainai,
    title={Agent Lightning: Train ANY AI Agents with Reinforcement Learning},
    author={Xufang Luo and Yuge Zhang and Zhiyuan He and Zilong Wang and ...},
    year={2025},
    eprint={2508.03680},
    archivePrefix={arXiv},
}
```
