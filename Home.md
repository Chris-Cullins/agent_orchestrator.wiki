# Home
## Project Snapshot
This repository delivers a Python-based SDLC agent orchestrator that chains planning, coding, testing, review, and documentation agents into repeatable workflows. It drives AI-assisted software delivery by coordinating prompt templates, run-report contracts, and workflow definitions. The stack centers on Python 3.10+, YAML workflow specs, and pluggable wrappers for Anthropic Claude and OpenAI Codex CLIs.

## Key Features
- File-driven workflow engine that persists state, artifacts, and run reports for every iteration.
- Modular agent wrappers that abstract Claude and Codex command-line integrations with shared execution templates.
- Rich prompt library covering planning, coding, QA, documentation, and review scenarios.
- Gate and loop-back controls that enforce quality checks, manual interventions, and retry policies.
- Comprehensive test suite spanning orchestrator logic, report ingestion, notifications, and shell scripts.

## Architecture Highlights
- Orchestrator core (`orchestrator.py`) manages dependency graphs, gating, retries, and state persistence under `.agents/runs/<run_id>/`.
- YAML-defined workflows, reusable prompt templates, and thin CLI wrappers delineate responsibilities across runner, reporting, gating, and notification subsystems.

## Important Directories
- `src/agent_orchestrator/`: Core package with orchestrator engine, CLI entry point, state management, reporting, gating, and utilities.
- `src/agent_orchestrator/workflows/`: Reference workflow definitions covering end-to-end SDLC loops, backlog mining, issue triage, and coverage repairs.
- `src/agent_orchestrator/prompts/`: Canonical agent prompt templates for each pipeline phase and specialized roles.
- `src/agent_orchestrator/wrappers/`: Adapter scripts that launch Claude or Codex binaries with standardized arguments.
- `tests/`: Pytest coverage for orchestrator behavior, wrappers, notifications, workflow execution, and utility scripts.
- `docs/`: Supplemental documentation, including the persisted state file schema and operational guides.

## Getting Started
### Prerequisites
- Python 3.10+ with `venv` support and pip.
- Git for cloning this repository and target projects.
- Access to an AI agent binary (`claude` CLI or `codex` exec) on the system PATH.
- Optional: PATH or environment variables pointing to custom agent executables.

### Setup
1. Clone the repo, create a virtual environment, and install dependencies:
   ```bash
   git clone <repo-url>
   cd agent_orchestrator
   python3 -m venv .venv
   source .venv/bin/activate
   pip install -r requirements.txt
   pip install -e .
   ```
2. Verify agent binaries and run orchestration workflows or tests:
   ```bash
   claude --version  # or codex --version
   python -m agent_orchestrator.cli run \
     --repo /path/to/target \
     --workflow src/agent_orchestrator/workflows/workflow.yaml \
     --wrapper src/agent_orchestrator/wrappers/claude_wrapper.py
   pytest
   ```

## Documentation Links
- [Architecture](Architecture.md) – High-level overview of orchestrator responsibilities, process flow, and component interactions.
- [SDLC Orchestrator Guide](sdlc_agents_orchestrator_guide.md) – Detailed walkthrough of agent contracts, workflow patterns, and operational guidance.
- [State File Schema](docs/state_file_schema.md) – Schema reference for persisted run state, including fields, lifecycle, and troubleshooting tips.
- [Agent Catalog](AGENTS.md) – Summary of supported agent roles and how they participate in orchestrated workflows.
