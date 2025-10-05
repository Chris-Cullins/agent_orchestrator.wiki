### State Management

#### `state.py`
Handles persistence and restoration of run state.

**Key Class:** `RunStatePersister`
- Saves run state to JSON at `.agents/runs/<run_id>/run_state.json`
- Enables workflow resumption via `--start-at-step`
- Atomic writes to prevent corruption

### Reporting

#### `reporting.py`
Parses and validates agent run reports.

**Key Class:** `RunReportReader`
- Reads JSON run reports with retry logic (default: 3 attempts with 0.2s delay)
- Optional JSON schema validation via `jsonschema` library
- Handles incomplete reports from still-running agents

**Run Report Structure:**
```json
{
  "schema": "run_report@v0",
  "run_id": "abc123",
  "step_id": "coding_impl",
  "agent": "coding",
  "status": "COMPLETED",
  "started_at": "2024-01-15T10:30:00Z",
  "ended_at": "2024-01-15T10:45:00Z",
  "artifacts": ["src/new_feature.py"],
  "metrics": {"duration_ms": 900000},
  "logs": ["Implemented feature X", "Tests passing"],
  "next_suggested_steps": ["code_review"],
  "gate_failure": false
}
```

### Gating System

#### `gating.py`
Controls conditional step execution.

**Key Classes:**
- **`GateEvaluator`**: Interface for gate evaluation
- **`AlwaysOpenGateEvaluator`**: Passes all gates (default)
- **`FileBackedGateEvaluator`**: Reads gate states from JSON file
- **`CompositeGateEvaluator`**: Chains multiple evaluators (all must pass)

**Use Case:** External CI systems can update a gate state file to block or unblock steps based on test results.

### Git Worktree Integration

#### `git_worktree.py`
Manages isolated git worktrees for workflow execution.

**Key Classes:**
- **`GitWorktreeManager`**: Creates and removes git worktrees
- **`GitWorktreeHandle`**: Metadata about a managed worktree

**Key Function:** `persist_worktree_outputs(worktree_path, repo_root, run_id)`
- Copies `.agents/runs/<run_id>` from worktree back to main repository

**Security Features:**
- Branch name validation to prevent injection attacks
- Path boundary checks to prevent escaping repository
- No shell=True usage in subprocess calls

### CLI Interface

#### `cli.py`
Command-line interface for running workflows.

**Key Function:** `run_from_args(args: Namespace)`
- Orchestrates workflow execution from CLI arguments
- Handles git worktree setup/teardown
- Configures notification services
- Supports resume from checkpoint via `--start-at-step`

### Claude CLI Wrapper

#### `wrappers/claude_wrapper.py`
Adapts the orchestrator's agent interface to the Claude CLI.

**Key Responsibilities:**
- Translates orchestrator arguments to Claude CLI format
- Enhances prompts with context and run report instructions
- Extracts or synthesizes run reports from Claude output
- Handles timeouts and error cases gracefully

## How It Works

### Execution Flow

1. **Initialization**
   - Load workflow YAML
   - Create run-specific directories: `reports/`, `logs/`, `artifacts/`, `manual_inputs/`
   - Initialize or restore `RunState`
   - Generate unique `run_id` (8-character hex)

2. **Main Loop** (polls at `poll_interval`, default 1.0s)
   ```
   while not (all_steps_finished or has_terminal_failure):
       progress = False
       progress |= launch_ready_steps()
       progress |= collect_reports()
       progress |= check_manual_steps()
       persist_state()
       if not progress: sleep(poll_interval)
   ```

3. **Step Launching** (`_launch_ready_steps`)
   - Iterate through workflow steps
   - Check if step is PENDING and not already running
   - Verify dependencies: all `needs` must be COMPLETED or SKIPPED
   - Verify gates: all gates must evaluate to True
   - Collect artifacts from dependency steps as environment variables
   - Launch agent subprocess via `StepRunner`
   - Mark step as RUNNING

4. **Report Collection** (`_collect_reports`)
   - Poll for run report files from active processes
   - Parse and validate reports
   - Handle gate failures with loop-back mechanism
   - Update step status based on report
   - Implement retry logic for failed steps
   - Remove completed processes from active tracking

5. **Loop-Back Mechanism** (`_handle_loop_back`)
   - Increment iteration count on source step
   - Reset target step and all downstream dependencies to PENDING
   - Requeue source step with `blocked_by_loop` flag
   - Fail step if `max_iterations` exceeded

6. **State Persistence**
   - Save complete run state to JSON after each loop iteration
   - Enables resumption from any checkpoint

### Dependency Artifact Propagation

When launching a step, artifacts from dependency steps are exposed as environment variables:

```bash
DEP_<STEP_ID>_ARTIFACT_0=/path/to/artifact1
DEP_<STEP_ID>_ARTIFACT_1=/path/to/artifact2
DEP_<STEP_ID>_ARTIFACTS=/path/to/artifact1,/path/to/artifact2
```

Special handling for GitHub issue artifacts:
```bash
ISSUE_MARKDOWN_PATH=/path/to/gh_issue_123.md
ISSUE_MARKDOWN_DIR=/path/to
ISSUE_MARKDOWN_FILENAME=gh_issue_123.md
```

### Git Worktree Workflow

When `--git-worktree` is enabled:
1. Create isolated worktree at `<repo>/.agents/worktrees/<branch_name>`
2. Execute entire workflow in worktree
3. Copy artifacts back to main repository under `.agents/runs/<run_id>/`
4. Remove worktree (unless `--git-worktree-keep` specified)

**Benefits:**
- Isolate workflow changes from main repository
- Enable parallel workflow execution
- Safe experimentation without affecting main codebase

## Important Functions/Classes

### `Orchestrator.__init__(...)`
Initializes the orchestrator with configuration and dependencies.

**Key Parameters:**
- `workflow`: Parsed workflow definition
- `repo_dir`: Target repository path
- `runner`: Configured `StepRunner` for launching agents
- `gate_evaluator`: Optional gate checker
- `max_attempts`: Retry limit per step (default: 2)
- `max_iterations`: Loop-back limit (default: 4)
- `pause_for_human_input`: Enable human-in-the-loop gates
- `start_at_step`: Resume from checkpoint

### `Orchestrator.run()`
Main execution loop. Continues until all steps complete or a terminal failure occurs.

**Exit Conditions:**
- All steps COMPLETED or SKIPPED
- Any step FAILED with attempts >= `max_attempts`

### `StepRunner.launch(...)`
Spawns an agent subprocess with appropriate context.

**Environment Variables Set:**
- `RUN_ID`, `STEP_ID`, `AGENT_ID`
- `REPO_DIR`, `PROMPT_PATH`, `REPORT_PATH`
- `ARTIFACTS_DIR`, `MANUAL_RESULT_PATH`
- `STEP_ATTEMPT`
- Dependency artifacts (see above)

**Returns:** `StepLaunch` handle for tracking process

### `RunReportReader.read(path)`
Parses agent run reports with retry logic.

**Error Handling:**
- Retries JSON parsing if file is incomplete
- Validates required fields
- Optional schema validation with `jsonschema`

**Raises:** `RunReportError` on validation failure

### `GitWorktreeManager.create(...)`
Creates an isolated git worktree for workflow execution.

**Security:**
- Validates branch names (alphanumeric, `/`, `_`, `-` only)
- Prevents path traversal attacks
- Checks path boundaries

**Returns:** `GitWorktreeHandle` with metadata

### `load_workflow(path)`
Loads and validates workflow YAML.

**Validation:**
- Required fields: `id`, `agent`, `prompt`
- No duplicate step IDs
- All dependencies exist
- All loop-back targets exist

**Raises:** `WorkflowLoadError` on validation failure

## Developer Notes

### Gotchas

1. **State Persistence Timing**: State is persisted after each main loop iteration, not after each step completes. This means a crash mid-iteration may lose recent progress.

2. **Loop-Back Semantics**: When a step loops back, it increments its own `iteration_count` but resets the target step and all downstream dependencies. The source step is requeued with `blocked_by_loop` set to prevent premature re-execution.

3. **Retry vs. Iteration**: Retries (`max_attempts`) handle transient failures; iterations (`max_iterations`) handle gate failures requiring upstream rework.

4. **Environment Variable Precedence**: Dependency artifacts are collected in step dependency order. If multiple dependencies produce artifacts with similar names, later dependencies may overwrite environment variables.

5. **Report Polling Race**: The orchestrator retries JSON parsing if a report file exists but is invalid, assuming the agent is still writing. Only marks FAILED if the process has exited.

6. **Path Resolution**: Prompt paths are resolved in this order:
   - Absolute path if exists
   - Local override: `<repo>/.agents/prompts/<filename>`
   - Relative to workflow root
   - Relative to repo root

### Best Practices

1. **Idempotent Steps**: Design agent steps to be idempotent since they may be retried or re-executed during loop-back.

2. **Artifact Naming**: Use descriptive, unique artifact names. The orchestrator automatically detects GitHub issue artifacts by pattern `gh_issue_*.md`.

3. **Prompt Templating**: Use `{run_id}` placeholder in prompts; it's automatically replaced by the orchestrator.

4. **Error Logging**: Include detailed logs in run reports. The orchestrator uses the last 3 log entries as `last_error` for failed steps.

5. **Gate Failures**: Set `gate_failure: true` in run reports to trigger loop-back instead of marking the step as failed.

6. **Manual Inputs**: When `human_in_the_loop: true` and `--pause-for-human-input` is set, the orchestrator waits for a JSON file at `manual_input_path` before completing the step.

### Testing Considerations

- Mock `subprocess.Popen` to test step launching
- Use `AlwaysOpenGateEvaluator` for testing without gate dependencies
- Override `poll_interval` to speed up tests
- Use `NullNotificationService` to disable notifications in tests

### Extension Points

1. **Custom Gate Evaluators**: Implement `GateEvaluator.evaluate()` for custom gate logic (e.g., query external APIs).

2. **Notification Services**: Implement `NotificationService` interface for custom notifications (email, Slack, webhooks).

3. **Custom Wrappers**: Create wrappers for different agent frameworks by implementing the expected CLI interface and run report format.

4. **Execution Templates**: Use `ExecutionTemplate` with custom format strings for non-Python agents.

## Usage Examples

### Running a Basic Workflow

```bash
python -m agent_orchestrator run \
  --repo /path/to/repo \
  --workflow workflows/workflow.yaml \
  --wrapper wrappers/claude_wrapper.py \
  --max-attempts 3 \
  --poll-interval 2.0
```

### Running with Git Worktree Isolation

```bash
python -m agent_orchestrator run \
  --repo /path/to/repo \
  --workflow workflows/workflow.yaml \
  --wrapper wrappers/claude_wrapper.py \
  --git-worktree \
  --git-worktree-branch feature/my-workflow \
  --git-worktree-ref origin/main
```

### Resuming from Checkpoint

```bash
python -m agent_orchestrator run \
  --repo /path/to/repo \
  --workflow workflows/workflow.yaml \
  --wrapper wrappers/claude_wrapper.py \
  --start-at-step coding_impl
```

This resets `coding_impl` and all downstream steps, preserving state from earlier steps.

### Running with External Gates

```bash
# Create gate state file
echo '{"ci.tests.passed": true}' > /tmp/gate_state.json

python -m agent_orchestrator run \
  --repo /path/to/repo \
  --workflow workflows/workflow.yaml \
  --wrapper wrappers/claude_wrapper.py \
  --gate-state-file /tmp/gate_state.json
```

Workflow step with gate:
```yaml
- id: deploy
  agent: deployer
  prompt: prompts/deploy.md
  needs: [code_review]
  gates: [ci.tests.passed]
```

### Using Custom Execution Template

```bash
python -m agent_orchestrator run \
  --repo /path/to/repo \
  --workflow workflows/workflow.yaml \
  --command-template "docker run --rm -v {repo}:/repo agent-image {agent} --prompt {prompt} --report {report}"
```

### Environment Variable Injection

```bash
python -m agent_orchestrator run \
  --repo /path/to/repo \
  --workflow workflows/workflow.yaml \
  --wrapper wrappers/claude_wrapper.py \
  --env API_KEY=secret123 \
  --env ENVIRONMENT=production \
  --issue-number 456
```

### Programmatic Usage

```python
from pathlib import Path
from agent_orchestrator.workflow import load_workflow
from agent_orchestrator.orchestrator import Orchestrator, build_default_runner
from agent_orchestrator.reporting import RunReportReader
from agent_orchestrator.state import RunStatePersister

# Load workflow
workflow = load_workflow(Path("workflows/workflow.yaml"))

# Configure components
repo_dir = Path("/path/to/repo")
runner = build_default_runner(
    repo_dir=repo_dir,
    wrapper=Path("wrappers/claude_wrapper.py"),
    default_env={"API_KEY": "secret"}
)
report_reader = RunReportReader()
state_persister = RunStatePersister(repo_dir / ".agents" / "run_state.json")

# Create and run orchestrator
orchestrator = Orchestrator(
    workflow=workflow,
    workflow_root=Path("workflows"),
    repo_dir=repo_dir,
    report_reader=report_reader,
    state_persister=state_persister,
    runner=runner,
    max_attempts=3,
    max_iterations=5,
)

orchestrator.run()
print(f"Workflow completed with run_id: {orchestrator.run_id}")
