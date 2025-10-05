# Workflow Definition & Prompting

## Overview
The workflow definition and prompting layer turns static YAML workflows into coordinated multi-agent runs. It loads workflow specifications, resolves prompt templates, launches agent subprocesses, collects their reports, and loops for iterative refinement when gates fail. This layer is the backbone that drives the SDLC pipelines declared under `src/agent_orchestrator/workflows/`.

## Key Components
- `src/agent_orchestrator/workflow.py`: YAML loader and validator that turns workflow files into `Workflow`/`Step` models.
- `src/agent_orchestrator/orchestrator.py`: Runtime engine that sequences steps, enforces dependencies, evaluates gates, manages retries/loops, and persists run state.
- `src/agent_orchestrator/runner.py`: Execution wrapper that materializes commands from templates, injects environment variables, and supervises agent subprocesses.
- Workflow templates in `src/agent_orchestrator/workflows/*.yaml`: Production-ready pipelines (architecture, issue-driven, PR review, coverage, etc.).
- Prompt templates in `src/agent_orchestrator/prompts/*.md`: Instruction payloads consumed by agents, referenced via the workflow definitions.
- Tests (`tests/test_prompt_resolution.py`, `tests/test_workflow_loopback.py`): Guard prompt resolution overrides and loop-back validation.

## How It Works
1. `load_workflow()` reads a YAML definition, validates structure (step IDs, dependencies, prompts), and produces a `Workflow` with `Step` instances keyed by ID.
2. `Orchestrator` bootstraps run-specific directories under `.agents/runs/<run_id>/`, loads or initializes `RunState`, and configures a gate evaluator and notification service.
3. The orchestrator loop launches ready steps (`_launch_ready_steps`) once dependencies, gates, and manual blocks clear. Prompt paths are resolved with repo-local overrides taking precedence.
4. `StepRunner.launch()` renders an execution command from `ExecutionTemplate`, appends default args, opens a log file, and spawns the agent subprocess with enriched environment variables (dependency artifacts, issue metadata, repo paths).
5. `_collect_reports()` polls running agents, parses run reports via `RunReportReader`, marks statuses, records artifacts/logs/metrics, and triggers retries or loop-backs on gate failures.
6. Loop-back steps increment iteration counters, reset downstream runtime state, and optionally block until the loop target completes again (`_handle_loop_back`).
7. `_check_manual_steps()` transitions WAITING_ON_HUMAN steps to COMPLETED once manual input files appear.
8. State is persisted after every cycle; notifications fire on failures or human-input pauses; processes are cleaned up on exit.

## Important Functions & Classes
- `load_workflow(path: Path) -> Workflow` (`src/agent_orchestrator/workflow.py:14`): Validates the YAML schema, deduplicates IDs, enforces presence of `prompt`/`agent`, normalizes optional lists (`needs`, `gates`, `next_on_success`), and injects metadata. Raises `WorkflowLoadError` for malformed definitions.
- `_validate_edges(steps: dict[str, Step])` (`workflow.py:52`): Ensures all dependency, next-step, and loop-back references point to declared steps.
- `Orchestrator.__init__` (`orchestrator.py:16`): Handles resume scenarios, run directory creation, run ID assignment, state initialization, and dependency injection (runner, gate evaluator, notifications).
- `Orchestrator.run()` (`orchestrator.py:69`): Main event loop coordinating launches, report collection, human checkpoints, termination conditions, and resource cleanup.
- `Orchestrator._resolve_prompt_path(prompt: str)` (`orchestrator.py:223`): Resolves prompts in priority order—absolute path, repo `.agents/prompts` override, workflow-relative, repo-relative—matching the behavior verified in `tests/test_prompt_resolution.py`.
- `Orchestrator._handle_loop_back(from_step, to_step)` (`orchestrator.py:296`): Implements iterative refinement by requeuing steps, tracking iteration counts, and resetting dependent steps while avoiding infinite loops.
- `StepRunner.launch(...) -> StepLaunch` (`runner.py:35`): Builds the subprocess command, configures logging, merges environment variables (including dependency artifact exports), and returns a handle encapsulating process, paths, and attempt metadata.
- `build_default_runner(...) -> StepRunner` (`orchestrator.py:361`): Helper that wires a Python wrapper command string into a ready-to-use `StepRunner` with standard log directories.

## Developer Notes
- Workflow YAML validation is strict: every step needs an `id`, `prompt`, `agent`; all references (`needs`, `next_on_success`, `loop_back_to`) must exist or `WorkflowLoadError` is raised.
- Prompt overrides: place files in `<repo>/.agents/prompts/` with matching filenames to supersede shared templates without editing workflow YAML.
- Gate-driven loop-backs rely on run reports setting `"gate_failure": true`; ensure agents honor this contract to trigger iterative refinement.
- Manual-input steps require both `human_in_the_loop: true` in the workflow and orchestrator `pause_for_human_input=True`; the orchestrator watches `<run>/manual_inputs/<run_id>__<step>.json`.
- Dependency artifacts are surfaced as environment vars (`DEP_<STEP>_ARTIFACT_<N>`) and comma-joined summaries; leverage these in downstream agents instead of filesystem scans.
- Retry behavior is capped by orchestrator `max_attempts`; loop iterations are capped by `max_iterations`. Failed steps exceeding limits end the workflow.
- When resuming with `start_at_step`, the orchestrator resets the specified step plus its transitive dependents—plan workflows accordingly.

## Usage Examples
### Loading and Running a Workflow
```python
from pathlib import Path
from agent_orchestrator.workflow import load_workflow
from agent_orchestrator.orchestrator import Orchestrator, build_default_runner
from agent_orchestrator.reporting import RunReportReader
from agent_orchestrator.state import RunStatePersister

workflow_path = Path("src/agent_orchestrator/workflows/workflow.yaml")
workflow = load_workflow(workflow_path)

repo_dir = Path.cwd()
runner = build_default_runner(
    repo_dir=repo_dir,
    wrapper=Path("scripts/run_agent.py"),
)
orchestrator = Orchestrator(
    workflow=workflow,
    workflow_root=workflow_path.parent,
    repo_dir=repo_dir,
    report_reader=RunReportReader(),
    state_persister=RunStatePersister(repo_dir / ".agents" / "run_state.json"),
    runner=runner,
    pause_for_human_input=True,  # if manual steps are present
)

orchestrator.run()
```

### Custom Workflow Definition Snippet
```yaml
steps:
  - id: code_review
    agent: code_review
    prompt: src/agent_orchestrator/prompts/06_code_review.md
    needs: [coding_impl]
    loop_back_to: coding_impl
    next_on_success: [manual_testing]
    gates: ["cr_blockers_cleared"]
    metadata:
      severity_threshold: P1
```

This produces a review gate that loops back to `coding_impl` when the review report flags `gate_failure: true`.
