# mini-swe-agent

**The minimal AI software engineering agent** — a lightweight, powerful coding agent that scores >74% on the SWE-bench verified benchmark.

Built by the Princeton & Stanford team behind [SWE-bench](https://swebench.com) and [SWE-agent](https://swe-agent.com).

---

## What is mini-swe-agent?

`mini-swe-agent` answers the question: **What if our agent was 100x simpler, and still worked nearly as well?**

Unlike heavyweight agents, `mini` has:

- **~100 lines of Python** for the core agent class — no fancy dependencies
- **Only bash as a tool** — works with literally any model, no tool-calling interface needed
- **Completely linear history** — every step just appends to messages, making it trivial to debug and fine-tune
- **Stateless execution** via `subprocess.run` — trivially sandboxable (swap `subprocess.run` for `docker exec`)

---

## Features

- **Widely adopted** — Used by Meta, NVIDIA, Essential AI, IBM, Nebius, Anyscale, Princeton, Stanford, and more
- **High performance** — >74% on SWE-bench verified benchmark
- **Multi-environment** — local, Docker/Podman, Singularity/Apptainer, bubblewrap, contree, and more
- **Model agnostic** — supports all models via litellm, openrouter, portkey, and more
- **Fast startup** — starts significantly faster than Claude Code

---

## Installation

```bash
pip install mini-swe-agent
```

Requires Python >= 3.10.

---

## Quick Start

```bash
# Run the agent on a task
mini --help
```

See the [quickstart guide](docs/quickstart.md) for detailed usage instructions.

---

## Project Structure

```
src/minisweagent/
├── agents/          # Core agent logic (~100 lines)
├── environments/    # Local, Docker, Singularity, etc.
├── models/          # LiteLLM model wrapper
└── run/             # Entry point scripts

tests/               # Test suite
docs/                # Full documentation
```

---

## Documentation

Full docs available in the `docs/` folder:

- [Quickstart](docs/quickstart.md)
- [FAQ](docs/faq.md)
- [Advanced: Control Flow](docs/advanced/control_flow.md)
- [Advanced: Environments](docs/advanced/environments.md)
- [Advanced: YAML Configuration](docs/advanced/yaml_configuration.md)
- [Advanced: v2 Migration Guide](docs/advanced/v2_migration.md)

---

## Contributing

See [docs/contributing.md](docs/contributing.md) and [CODE_OF_CONDUCT](.github/CODE_OF_CONDUCT.md).

---

## License

MIT License — see [LICENSE.md](LICENSE.md) for details.
