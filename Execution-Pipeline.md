# Execution Pipeline

## Overview
- Manages end-to-end agent workflow execution: loads workflows, launches steps as subprocesses, monitors progress, persists state, and handles notifications.
- Coordinates gating, human-in-the-loop pauses, retry policies, loop-back iterations, and artifact hand-offs between steps.
- Provides CLI tooling for running workflows locally or inside isolated git worktrees with configurable runners and gate evaluators.

## Key Components
- `src/agent_orchestrator/orchestrator.py` — Core orchestration loop that launches steps, ingests reports, persists run state, and surfaces notifications.
- `src/agent_orchestrator/runner.py` — StepRunner abstraction that materializes subprocess commands from execution templates and manages per-step logging.
- `src/agent_orchestrator/workflow.py` — YAML workflow loader with validation for dependencies, loop-back edges, and duplicate step IDs.
- `src/agent_orchestrator/workflows/*.yaml` — Default workflow definitions for full and lightweight SDLC pipelines.
- `src/agent_orchestrator/gating.py` — Gate evaluators (always-open, file-backed, composite) used to block step launches until external conditions are met.
- `src/agent_orchestrator/state.py` — JSON-backed RunState persistence for resuming and inspecting runs.
- `src/agent_orchestrator/cli.py` — Command-line entry point that wires together workflows, runners, gating, notifications, worktrees, and orchestrator settings.
- `src/agent_orchestrator/models.py` — Shared data models for workflows, step runtime state, run reports, and status enums.
- `src/agent_orchestrator/wrappers/claude_wrapper.py` — Example wrapper that adapts the orchestrator contract to the Claude CLI, ensuring run reports are emitted.

## How It Works
1. **Workflow Loading**: CLI resolves the workflow YAML, loads it through `load_workflow`, and validates graph structure before orchestration begins.
2. **Runner Configuration**: CLI constructs a `StepRunner` either via a custom command template or the default Python wrapper; environment overrides and extra arguments are injected here.
3. **Run Bootstrapping**: `Orchestrator` prepares a `.agents/runs/<run_id>/` workspace with dedicated subdirectories for reports, logs, artifacts, and human input, then initializes `RunState`.
4. **Main Loop**:
   - `_launch_ready_steps` checks dependencies, gates, attempts, and human pause flags before spawning subprocesses via `StepRunner`. Dependency artifacts are exposed as env vars.
   - `_collect_reports` polls finished processes, reads JSON run reports, updates runtime metadata, handles gate-triggered loop-backs, and schedules retries or failures.
   - `_check_manual_steps` transitions steps waiting on human input once `manual_result.json` exists.
   - After each cycle, run state is persisted; notifications start at run begin and stop during teardown.
5. **Loop-back & Iterations**: If a report sets `gate_failure` and the step declares `loop_back_to`, `_handle_loop_back` resets the target path, enqueues upstream steps, and enforces `max_iterations`.
6. **Retries & Failures**: Steps failing without exceeding `max_attempts` are reset to pending; terminal failures or full completion exit the loop.
7. **Notifications**: `RunContext` and `StepNotification` records are sent through the configured `NotificationService` for run start, failures, and manual-input waits.
8. **Worktree Automation**: Optional git worktree support clones an isolated checkout, runs the workflow there, persists artifacts, and cleans up unless `--git-worktree-keep` is set.

## Important Functions/Classes
- `Orchestrator.__init__` (`src/agent_orchestrator/orchestrator.py:22`) — Initializes run directories, state persistence, optional resume logic, and notification services.
- `Orchestrator.run` (`src/agent_orchestrator/orchestrator.py:79`) — Main execution loop coordinating launches, report collection, human input, and lifecycle events.
- `Orchestrator._collect_dependency_artifacts` (`src/agent_orchestrator/orchestrator.py:226`) — Aggregates artifact paths from dependency steps and exports them as env vars for downstream agents.
- `Orchestrator._handle_loop_back` (`src/agent_orchestrator/orchestrator.py:358`) — Implements loop-back semantics, tracking iteration counts and resetting the affected portion of the workflow DAG.
- `StepRunner.launch` (`src/agent_orchestrator/runner.py:45`) — Renders the command template, prepares log files, sets agent-specific environment variables, and starts the subprocess.
- `ExecutionTemplate.build` (`src/agent_orchestrator/runner.py:16`) — Applies the format string to the provided context and tokenizes it safely via `shlex.split`.
- `load_workflow` (`src/agent_orchestrator/workflow.py:15`) — Loads and validates workflow YAML, instantiating `Step` models with metadata used by the orchestrator.
- `build_runner` (`src/agent_orchestrator/cli.py:55`) — CLI helper that chooses between a custom command template or the default wrapper and configures base env overrides.
- `RunStatePersister.save/load` (`src/agent_orchestrator/state.py:9`) — Serializes runtime details to JSON to support crash recovery and `--start-at-step` resumptions.
- `FileBackedGateEvaluator.evaluate` (`src/agent_orchestrator/gating.py:25`) — Reads gate flags from JSON to conditionally allow step launches without modifying code.
- `claude_wrapper.main` (`src/agent_orchestrator/wrappers/claude_wrapper.py:61`) — Demonstrates hooking a third-party CLI into the orchestrator contract, generating run reports even when the agent output is incomplete.

## Developer Notes
- Run directories (`.agents/runs/<run_id>`) are isolated per execution; always access artifacts relative to the repo root or via env vars provided by the orchestrator.
- When resuming with `--start-at-step`, the orchestrator rewinds the specified step and its downstream dependencies; ensure associated prompts and artifacts remain available.
- Gate failure loops respect `max_iterations`; design workflows to avoid infinite loops by updating artifacts or gating conditions between iterations.
- Agents must emit valid run reports; wrappers should normalize or synthesize reports to avoid orphaned runs.
- Manual steps require `--pause-for-human-input`; without it, human-in-the-loop steps complete immediately after the agent finishes.
- Worktree mode copies artifacts back to the main repo via `persist_worktree_outputs`; avoid writing outside `.agents/` within the worktree to ensure clean synchronization.

## Usage Examples
- **Run orchestrator with default wrapper**:
  ```bash
  agent-orchestrator run \
    --repo /path/to/project \
    --workflow src/agent_orchestrator/workflows/workflow.yaml \
    --wrapper src/agent_orchestrator/wrappers/claude_wrapper.py \
    --env ANTHROPIC_AUTH_TOKEN=... \
    --log-level DEBUG
  ```
- **Resume a run at `code_review`**:
  ```bash
  agent-orchestrator run \
    --repo /path/to/project \
    --workflow src/agent_orchestrator/workflows/workflow.yaml \
    --wrapper src/agent_orchestrator/wrappers/claude_wrapper.py \
    --start-at-step code_review
  ```
- **Launch with file-backed gating and worktree isolation**:
  ```bash
  agent-orchestrator run \
    --repo /path/to/project \
    --workflow src/agent_orchestrator/workflows/lightweight_workflow.yaml \
    --wrapper src/agent_orchestrator/wrappers/claude_wrapper.py \
    --gate-state-file config/gates.json \
    --git-worktree \
    --git-worktree-root /tmp/worktrees \
    --pause-for-human-input
  ```
- **Integrate a custom command template**:
  ```bash
  agent-orchestrator run \
    --repo /path/to/project \
    --workflow src/agent_orchestrator/workflows/workflow.yaml \
    --command-template "poetry run agents --run {run_id} --step {step_id} --prompt {prompt} --report {report}" \
    --env RUN_ENV=staging
  ```
- **Authoring workflow YAML**:
  ```yaml
  steps:
    - id: analyze
      agent: research
      prompt: prompts/analyze.md
      needs: []
      next_on_success: [implement]
    - id: implement
      agent: coding
      prompt: prompts/implement.md
      needs: [analyze]
      loop_back_to: analyze
  ```
  Ensure every referenced `needs`, `next_on_success`, and `loop_back_to` points to a declared step to pass loader validation.
