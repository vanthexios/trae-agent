> **Upstream Attribution:** Vanthex English Edition of [bytedance/trae-agent](https://github.com/bytedance/trae-agent), originally developed by its upstream authors and distributed under the **MIT** license. All original `LICENSE`, `NOTICE`, and copyright notices are preserved intact.

<p align="center">
  <a href="https://vanthex.io">
    <img src="./assets/vanthex-logo.png" alt="Vanthex Logo" width="220" />
  </a>
</p>

<h1 align="center">Trae Agent — Vanthex English Edition</h1>

<p align="center">
  LLM-powered CLI agent for autonomous software engineering, repository editing, shell execution, and MCP tools.<br />
  <strong>Maintained English Distribution by <a href="https://vanthex.io">Vanthex Labs, Inc.</a></strong>
</p>

<p align="center">
  <a href="https://vanthex.io"><img src="https://img.shields.io/badge/Website-vanthex.io-111111?style=flat-square" alt="Website" /></a>
  <a href="https://vanthex.io/docs/"><img src="https://img.shields.io/badge/Docs-vanthex.io%2Fdocs-111111?style=flat-square" alt="Docs" /></a>
  <a href="https://github.com/vanthexios"><img src="https://img.shields.io/badge/GitHub-vanthexios-181717?style=flat-square&logo=github" alt="GitHub" /></a>
  <a href="https://x.com/vanthex"><img src="https://img.shields.io/badge/X-@vanthex-000000?style=flat-square&logo=x" alt="X" /></a>
  <a href="https://www.linkedin.com/company/vanthex/"><img src="https://img.shields.io/badge/LinkedIn-Vanthex-0A66C2?style=flat-square&logo=linkedin" alt="LinkedIn" /></a>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/License-MIT-2563EB?style=flat-square" alt="License" /></a>
</p>

---

## Overview

Trae Agent is a lightweight, provider-agnostic software engineering agent written in Python. It integrates bash execution, structured file editing, sequential thinking, trajectory logging, and optional MCP servers behind a single YAML configuration.

## Key Capabilities

- **Multi-Provider Support**: Works with OpenAI, Anthropic, OpenRouter, Ollama, and OpenAI-compatible endpoints.
- **Engineering Toolset**: Built-in file editor, shell runner, task completion tools, and MCP client support.
- **Execution Trajectories**: Records full step-by-step agent traces for auditing and evaluation.
- **Fast Setup with `uv`**: Minimal dependency footprint (~3 MB repo) for rapid customization.

## Quick Start

### Clone Repository

```bash
git clone https://github.com/vanthexios/trae-agent.git
cd trae-agent
```

### Installation & Setup

Requires **Python 3.12+** and **`uv`**.

```bash
uv sync --all-extras
source .venv/bin/activate
cp trae_config.yaml.example trae_config.yaml
```

### Basic Usage

Add your provider API key and model name in `trae_config.yaml`, then run:

```bash
trae-cli run "Fix failing unit tests in ./tests"
```

## License

Distributed under the **MIT** license. See [`LICENSE`](./LICENSE) for full legal terms and preserved original copyright notices.

---

## Vanthex Official Links & Support

| Channel | Link |
| --- | --- |
| Website | [https://vanthex.io](https://vanthex.io) |
| Documentation | [https://vanthex.io/docs/](https://vanthex.io/docs/) |
| GitHub | [https://github.com/vanthexios](https://github.com/vanthexios) |
| X (Twitter) | [https://x.com/vanthex](https://x.com/vanthex) |
| LinkedIn | [https://www.linkedin.com/company/vanthex/](https://www.linkedin.com/company/vanthex/) |
| Community | [https://vanthex.io/community/](https://vanthex.io/community/) |
| System Status | [https://status.vanthex.io/](https://status.vanthex.io/) |
| Contact | [founder@vanthex.io](mailto:founder@vanthex.io) · [support@vanthex.io](mailto:support@vanthex.io) |
