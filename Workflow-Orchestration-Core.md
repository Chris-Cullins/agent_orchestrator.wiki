# Workflow Orchestration Core

**Overview**  
Workflow Orchestration Core coordinates multi-agent automation runs: it loads YAML workflows, prepares per-run sandboxes, launches agent subprocesses, and tracks progress, retries, gates, notifications, and artifacts (`src/agent_orchestrator/orchestrator.py:22`). The CLI provides operational entry points for repo-scoped executions, environment injection, and optional git worktrees (`src/agent_orchestrator/cli.py:82`).

**Key Components**  
- `Orchestrator` maintains run lifecycle, state, and notifications while supervising steps (`src/agent_orchestrator/orchestrator.py:22`).  
- `StepRunner` turns workflow steps into subprocess launches with logging and environment shaping (`src/agent_orchestrator/runner.py:38`).  
- Workflow loaders validate YAML definitions into `Workflow` and `Step` models (`src/agent_orchestrator/workflow.py:13`).  
- Runtime state is persisted through `RunState`, `StepRuntime`, and `RunStatePersister` for interruption-safe runs (`src/agent_orchestrator/models.py:95`, `src/agent_orchestrator/state.py:8`).  
- Gate evaluators and notification services integrate external approvals and alerting hooks (`src/agent_orchestrator/gating.py:8`, `src/agent_orchestrator/orchestrator.py:544`).

**How It Works**  
- The CLI parses arguments, resolves workflow paths, sets up optional worktrees/log destinations, and instantiates dependencies before delegating to the orchestrator (`src/agent_orchestrator/cli.py:82`).  
- `load_workflow` reads YAML, validates structure, and builds the in-memory DAG with dependency edges and loop-back instructions (`src/agent_orchestrator/workflow.py:13`).  
- During initialization, the orchestrator restores prior state when resuming or creates a fresh run directory tree in `.agents/runs/<run_id>` with isolated logs, reports, and artifacts (`src/agent_orchestrator/orchestrator.py:76`).  
- The main loop interleaves launching pending steps, harvesting run reports, and checking for human inputs until all steps finish or a terminal failure is reached (`src/agent_orchestrator/orchestrator.py:110`).  
- Each launched step receives a templated command, enriched environment variables, and dedicated log/report paths; completion feeds back metrics, artifacts, and gate outcomes for downstream scheduling (`src/agent_orchestrator/runner.py:58`, `src/agent_orchestrator/orchestrator.py:223`).  
- Gate failures with loop-backs and retry thresholds drive targeted resets while preserving iteration counters to avoid infinite loops (`src/agent_orchestrator/orchestrator.py:231`, `src/agent_orchestrator/orchestrator.py:465`).

**Important Functions/Classes**  
- `Orchestrator.run` drives the polling loop, persistence cadence, and completion logic (`src/agent_orchestrator/orchestrator.py:110`).  
- `_launch_ready_steps` enforces dependency completion, gate checks, and manual-step gating before delegating process creation (`src/agent_orchestrator/orchestrator.py:140`).  
- `_collect_reports` ingests JSON results, handles schema errors, evaluates gate outcomes, coordinates retries, and captures failure context (`src/agent_orchestrator/orchestrator.py:199`).  
- `_collect_dependency_artifacts` injects upstream artifact paths (including GitHub issue markdown hints) into child environments (`src/agent_orchestrator/orchestrator.py:344`).  
- `_handle_loop_back` orchestrates iterative improvement cycles by resetting targeted segments of the DAG while tracking iteration counts (`src/agent_orchestrator/orchestrator.py:465`).  
- `ExecutionTemplate.build` provides safe command tokenization, avoiding shell string pitfalls (`src/agent_orchestrator/runner.py:13`).  
- `StepRunner.launch` attaches logging, env vars, and manual-input plumbing before starting the subprocess (`src/agent_orchestrator/runner.py:58`).  
- `RunState.to_dict` and `RunStatePersister.save` serialize durable progress snapshots for recovery and audits (`src/agent_orchestrator/models.py:105`, `src/agent_orchestrator/state.py:13`).  
- `CompositeGateEvaluator` lets multiple gate sources collectively decide scheduling eligibility (`src/agent_orchestrator/gating.py:41`).  
- `build_runner` CLI helper chooses between wrapper scripts and custom command templates while validating inputs (`src/agent_orchestrator/cli.py:42`).

**Developer Notes**  
- Always set `max_attempts` and `max_iterations` to align with agent reliability; loop-backs consume iterations per failure and will hard-fail when limits are hit (`src/agent_orchestrator/orchestrator.py:231`).  
- Manual steps require `--pause-for-human-input` plus human-in-the-loop flags; without a produced JSON file, steps stay blocked (`src/agent_orchestrator/orchestrator.py:257`).  
- Reports must conform to `RunReportReader` expectations; incomplete or invalid JSON immediately triggers retries/failures (`src/agent_orchestrator/orchestrator.py:207`).  
- Keep prompts overrideable by placing files under `.agents/prompts`; `_resolve_prompt_path` checks repo overrides before workflow defaults (`src/agent_orchestrator/orchestrator.py:389`).  
- Gate state files should be resilient to partial writes; `FileBackedGateEvaluator` falls back to closed gates when JSON parses fail (`src/agent_orchestrator/gating.py:20`).  
- When integrating new notification channels, ensure `NotificationService` implementations tolerate failures, because orchestrator catches and logs exceptions but continues (`src/agent_orchestrator/orchestrator.py:544`).  
- YAML workflows must define unique step IDs and valid dependency edges; `_validate_edges` fails fast on any mismatch to avoid runtime surprises (`src/agent_orchestrator/workflow.py:58`).  
- Clean up worktrees or preserve them via `--git-worktree-keep`; otherwise outputs are persisted then worktrees removed automatically (`src/agent_orchestrator/cli.py:200`).

**Usage Examples**  
- Run the orchestrator against the provided workflow with an explicit wrapper:  
  ```bash
  agent-orchestrator run \
    --repo /path/to/repo \
    --workflow src/agent_orchestrator/workflows/workflow.yaml \
    --wrapper ./bin/codex-wrapper.sh \
    --env ANTHROPIC_API_KEY=*** \
    --poll-interval 2.0 \
    --pause-for-human-input
  ```
- Customize the launch command via template instead of a wrapper to interop with another runtime (placeholders mirror `ExecutionTemplate` context):  
  ```bash
  agent-orchestrator run \
    --repo /path/to/repo \
    --workflow src/agent_orchestrator/workflows/lightweight_workflow.yaml \
    --command-template "uv run agents.py --run {run_id} --step {step_id} --agent {agent} --prompt {prompt} --report {report}"
  ```
- Use `--start-at-step code_review` to requeue downstream steps after manual fixes; the orchestrator reloads the latest run state and resets the affected subgraph (`src/agent_orchestrator/cli.py:137`).
