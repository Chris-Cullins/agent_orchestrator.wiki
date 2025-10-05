# Environment & Gate Automation

## Overview
This area coordinates how workflows run, how steps are gated, and how orchestrated runs interact with the runtime environment. It covers local and CI execution, run-state management, git worktree isolation, and helper scripts for scheduled or ad-hoc automation. Together, these components let us safely launch multi-step agent workflows, enforce run conditions, and persist outputs back into the primary repository.

## Key Components
- `.github/workflows/ci.yml`: CI pipeline with linting, type checking, and test coverage upload.
- `src/agent_orchestrator/gating.py`: Pluggable gate evaluators controlling whether a step may execute.
- `src/agent_orchestrator/orchestrator.py`: Core run loop that launches steps, persists state, and handles notifications.
- `src/agent_orchestrator/runner.py`: Step runner abstraction that materializes subprocess commands and log capture.
- `src/agent_orchestrator/workflow.py`: YAML workflow loader that validates graph structure and builds `Workflow` objects.
- `src/agent_orchestrator/git_worktree.py`: Utilities for provisioning temporary git worktrees and syncing artifacts back.
- `src/agent_orchestrator/scripts/*.sh`: Bash helpers for systemd timer installation and manual workflow execution.
- `src/agent_orchestrator/workflows/*.yaml`: Example workflow definitions illustrating pipeline structure and gate usage.

## How It Works
1. **Workflow Definition**: YAML files declare ordered steps, dependencies (`needs`), gates, loop-back behavior, and metadata. `load_workflow()` validates referential integrity before the orchestrator ever runs.
2. **State & Run Directory**: `Orchestrator` initializes a run directory under `.agents/runs/<run_id>/`, wires the `RunStatePersister` to a run-specific state file, and (optionally) resumes from a persisted state when `start_at_step` is provided.
3. **Gating**: Each pending step must have all dependencies completed and all gate checks pass. Gate evaluation is delegated to the configured `GateEvaluator` chain, allowing file-backed and custom gates.
4. **Launching Steps**: When a step is eligible, `_launch_ready_steps()` resolves prompt files (with repo overrides), wires artifact environment variables, and calls `StepRunner.launch()` to start the agent wrapper subprocess while capturing logs.
5. **Report Handling**: `_collect_reports()` polls active processes, parses run reports via `RunReportReader`, updates step runtime metadata, and handles loop-back semantics when a gate failure is reported.
6. **Notification Hooks**: `RunContext` and `StepNotification` objects flow into `NotificationService` implementations to emit lifecycle events (start, failure, manual input).
7. **Retries & Iterations**: Failed steps are retried up to `max_attempts`. Loop-back steps track `iteration_count` and reset downstream steps until max iterations are reached.
8. **Artifacts & Git Worktrees**: `persist_worktree_outputs()` copies `.agents` output from a worktree back to the main repo after the run. Worktree lifecycle is managed with `GitWorktreeManager.create()` and `remove()` for isolation.
9. **Automation & Scheduling**: Bash scripts wrap the orchestrator CLI to simplify manual runs (`run_workflow.sh`) and systemd-based scheduling (`install_systemd_timer.sh`).
10. **CI Gate**: GitHub Actions ensure Python lint, type check, and tests succeed before merge, reinforcing gate automation at the repo level.

## Important Functions/Classes
- `GateEvaluator` (`gating.py`): Base interface for gate checks. Extend this to integrate new gating sources.
- `FileBackedGateEvaluator`: Reads gate states from JSON (`{ "gate_name": true/false }`). On malformed JSON it safely treats all gates as closed (`False` default).
- `CompositeGateEvaluator`: Chains evaluators and short-circuits on the first failure. Defaults to `AlwaysOpenGateEvaluator` to preserve permissive behavior when no gates are provided.
- `Orchestrator.run()` (`orchestrator.py`): Main event loop that launches, monitors, and closes out steps, coordinating notifications and persistence.
- `Orchestrator._handle_loop_back()`: Implements loop-back behavior after gate failures, resetting affected steps and incrementing iteration counts.
- `StepRunner.launch()` (`runner.py`): Builds the subprocess command from `ExecutionTemplate`, configures environment variables (artifact paths, issue metadata), and streams stdout/stderr to log files.
- `load_workflow()` (`workflow.py`): Loads YAML, instantiates `Step` objects, enforces uniqueness and dependency integrity, and assembles a `Workflow`.
- `GitWorktreeManager.create()` / `remove()` (`git_worktree.py`): Provision isolated working trees for a run, validating branch names and locations for safety.
- `persist_worktree_outputs()`: Copies `.agents/runs/<run_id>` artifacts from the worktree back into the primary repo.
- `install_systemd_timer.sh`: Generates user-level systemd service/timer units, creates lock-protected runner scripts, and optionally launches the timer immediately.
- `run_workflow.sh`: Validates input paths, normalizes them to absolute, and executes `python3 -m src.agent_orchestrator run ...` for ad-hoc runs.

## Developer Notes
- Closed gates block step launch without failing the run; ensure gate files or evaluators eventually flip to `True` to avoid starvation.
- Run report parsing is tolerant of transient write states; ensure agent wrappers write complete JSON before exit to avoid spurious failures.
- Loop-back logic can cause repeated work; design workflows with clear exit gates and reasonable `max_iterations` to prevent endless loops.
- Artifact environment variables (`DEP_<STEP>_ARTIFACT_*`) are absolute paths—downstream steps should treat them as immutable inputs.
- `StepRunner.launch()` always ensures log directories exist; prefer letting it manage log paths instead of pre-creating files.
- When adding new gate evaluators, return booleans quickly and avoid I/O heavy checks inside the main run loop.
- Git worktree operations rely on `git` availability; handle `GitWorktreeError` when running on minimal environments or consider feature-flagging worktree usage.
- Systemd installer script enforces presence of Python helper and supports dry runs via `SKIP_SYSTEMCTL`; use wrapper args/env flags to customize orchestrator invocation.
- CI workflow assumes editable installs (`pip install -e ".[dev]"`); keep setup extras synchronized with lint/type/test dependencies.

## Usage Examples
- **Ad-hoc workflow run**:
  ```bash
  ./src/agent_orchestrator/scripts/run_workflow.sh \
    --repo ~/repos/customer-api \
    --workflow src/agent_orchestrator/workflows/workflow.yaml \
    --wrapper src/agent_orchestrator/wrappers/claude_wrapper.py
  ```
- **Install systemd timer** to trigger a workflow every 30 minutes:
  ```bash
  ./src/agent_orchestrator/scripts/install_systemd_timer.sh install \
    --repo ~/repos/customer-api \
    --workflow src/agent_orchestrator/workflows/workflow_pr_review_fix.yaml \
    --wrapper src/agent_orchestrator/wrappers/codex_wrapper.py \
    --calendar '*/30:00' \
    --unit-name customer-api-pr
  ```
- **Custom gate evaluator**:
  ```python
  from pathlib import Path
  from src.agent_orchestrator.gating import CompositeGateEvaluator, FileBackedGateEvaluator

  gate_eval = CompositeGateEvaluator(
      FileBackedGateEvaluator(Path("/var/run/workflow_gates.json")),
      CustomDeploymentGate(),
  )
  orchestrator = Orchestrator(..., gate_evaluator=gate_eval)
  ```
- **Worktree run with artifact persistence**:
  ```python
  manager = GitWorktreeManager(Path.cwd())
  handle = manager.create(branch="agents/run-hotfix", ref="origin/main")
  try:
      run_agents(handle.path)
      persist_worktree_outputs(handle.path, manager.repo_root, run_id)
  finally:
      manager.remove(handle)
  ```
- **CI execution** (lint, type check, tests) happens automatically on pushes/PRs via `.github/workflows/ci.yml`; replicate locally with:
  ```bash
  pip install -e ".[dev]"
  ruff check .
  mypy src/agent_orchestrator
  pytest
  ```
