### Directory Structure

Each workflow run creates an isolated directory structure:

```
.agents/runs/<run_id>/
├── reports/           # Agent run reports (JSON)
├── logs/              # Process stdout/stderr logs
├── artifacts/         # Step output artifacts
├── manual_inputs/     # Human-in-the-loop inputs (optional)
└── run_state.json     # Persistent workflow state
```

### Step Lifecycle States

```
PENDING → RUNNING → COMPLETED
            ↓
         FAILED (retry if attempts < max_attempts)
            ↓
         PENDING (retry)

RUNNING → WAITING_ON_HUMAN → COMPLETED
```

### Loop-Back Mechanism

When a step reports `gate_failure: true`:

1. Increment the failing step's `iteration_count`
2. Reset the `loop_back_to` target step to PENDING
3. Reset all downstream steps that depend on the target
4. Mark the failing step as PENDING with `blocked_by_loop` set
5. Wait for target step to complete before re-running failing step
6. Enforce `max_iterations` limit to prevent infinite loops

## Important Classes and Functions

### `Orchestrator`

**Purpose**: Main workflow execution coordinator

**Key Methods**:

- `run()`: Primary execution loop that manages step lifecycle until completion or failure
- `_launch_ready_steps()`: Identifies and launches steps whose dependencies are satisfied
- `_collect_reports()`: Polls for and processes completed run reports
- `_handle_loop_back(from_step, to_step)`: Implements quality gate loop-back logic
- `_collect_dependency_artifacts(step)`: Builds environment variables from upstream artifacts
- `_resolve_prompt_path(prompt)`: Resolves prompt file paths with local override support

**Configuration Parameters**:

```python
Orchestrator(
    workflow=workflow,           # Workflow definition
    workflow_root=Path,          # Base path for workflow files
    repo_dir=Path,               # Target repository
    report_reader=reader,        # Report parser
    state_persister=persister,   # State persistence
    runner=runner,               # Process launcher
    poll_interval=1.0,           # Report polling frequency (seconds)
    max_attempts=2,              # Retry limit per step
    max_iterations=4,            # Loop-back iteration limit
    pause_for_human_input=False, # Enable human-in-the-loop
    start_at_step=None,          # Resume from specific step
)
```

### `StepRunner`

**Purpose**: Launches individual agent processes with proper context

**Key Methods**:

- `launch(step, run_id, report_path, ...)`: Creates and starts a subprocess for the step

**Returns**: `StepLaunch` dataclass containing:
  - `process`: Running subprocess handle
  - `report_path`: Expected location of run report
  - `log_path`: Process output log file
  - `log_handle`: Open file handle for logging

**Environment Variables Set**:

```bash
RUN_ID                    # Unique run identifier
STEP_ID                   # Current step identifier
AGENT_ID                  # Agent name
REPO_DIR                  # Repository path
PROMPT_PATH               # Prompt file path
REPORT_PATH               # Expected report output path
MANUAL_RESULT_PATH        # Manual input path (if applicable)
STEP_ATTEMPT              # Current attempt number
ARTIFACTS_DIR             # Artifact storage directory
DEP_<STEP>_ARTIFACT_<N>   # Individual dependency artifacts
DEP_<STEP>_ARTIFACTS      # Comma-separated artifact list
ISSUE_MARKDOWN_PATH       # GitHub issue file path (if present)
```

### `ExecutionTemplate`

**Purpose**: Builds subprocess commands from format strings

**Usage**:

```python
template = ExecutionTemplate(
    "{python} {wrapper} --run-id {run_id} --step-id {step_id} "
    "--agent {agent} --prompt {prompt} --repo {repo} --report {report}"
)

command = template.build({
    "python": sys.executable,
    "wrapper": "/path/to/wrapper.py",
    "run_id": "abc123",
    "step_id": "coding_impl",
    "agent": "coding",
    "prompt": "/path/to/prompt.md",
    "repo": "/path/to/repo",
    "report": "/path/to/report.json",
})
# Returns: ["/usr/bin/python3", "/path/to/wrapper.py", "--run-id", "abc123", ...]
```

### `RunReportReader`

**Purpose**: Parses and validates agent execution reports

**Key Features**:

- Optional JSON schema validation
- Retry logic for incomplete/corrupt files (up to 3 attempts with 0.2s delay)
- Validates required fields: `schema`, `run_id`, `step_id`, `agent`, `status`, `started_at`, `ended_at`
- Parses optional fields: `artifacts`, `metrics`, `logs`, `gate_failure`

**Report Format**:

```json
{
  "schema": "run_report@v0",
  "run_id": "abc123",
  "step_id": "coding_impl",
  "agent": "coding",
  "status": "COMPLETED",
  "started_at": "2025-01-15T10:00:00Z",
  "ended_at": "2025-01-15T10:05:30Z",
  "artifacts": ["src/new_feature.py", "tests/test_feature.py"],
  "metrics": {"duration_ms": 330000},
  "logs": ["Implemented feature X", "Added tests"],
  "gate_failure": false
}
```

### `load_workflow(path)`

**Purpose**: Load and validate workflow YAML definitions

**Validation Rules**:

- Must contain a `steps` list
- Each step requires: `id`, `agent`, `prompt`
- Step IDs must be unique
- Dependency references (`needs`, `next_on_success`, `loop_back_to`) must exist
- No circular dependencies

**Example Workflow**:

```yaml
name: dev_workflow
description: Development workflow with review loop
steps:
  - id: coding
    agent: coder
    prompt: prompts/code.md
    needs: []
    
  - id: review
    agent: reviewer
    prompt: prompts/review.md
    needs: [coding]
    loop_back_to: coding  # Re-run coding if review fails
    
  - id: merge
    agent: merger
    prompt: prompts/merge.md
    needs: [review]
```

## Developer Notes

### Gotchas and Best Practices

1. **Report Timing**: Agents must write reports atomically. The orchestrator retries parsing up to 3 times to handle partial writes, but concurrent writes can still cause issues.

2. **Loop-Back Complexity**: When implementing loop-back logic:
   - The failing step is requeued to PENDING
   - The target step and all downstream dependencies are reset
   - The failing step sets `blocked_by_loop` to prevent premature execution
   - Always check that `iteration_count` doesn't exceed `max_iterations`

3. **Artifact Propagation**: Dependency artifacts are exposed via environment variables:
   ```python
   # For step B depending on step A:
   DEP_A_ARTIFACT_0=/path/to/first/artifact
   DEP_A_ARTIFACT_1=/path/to/second/artifact
   DEP_A_ARTIFACTS=/path/to/first/artifact,/path/to/second/artifact
   ```

4. **Prompt Resolution Order**:
   - Absolute paths are used as-is
   - Check for local override in `<repo>/.agents/prompts/<filename>`
   - Check relative to workflow root
   - Check relative to repository root
   - Raise `FileNotFoundError` if not found

5. **State Persistence**: State is persisted after every progress cycle. On resume with `--start-at-step`, the orchestrator:
   - Loads existing state from most recent run
   - Resets specified step and all downstream dependencies to PENDING
   - Preserves iteration counts for loop-back tracking

6. **Process Cleanup**: Always cleanup processes in `finally` blocks:
   ```python
   try:
       orchestrator.run()
   finally:
       orchestrator._cleanup_processes()  # Terminates running processes
       orchestrator._persist_state()       # Saves final state
   ```

### Common Patterns

**Custom Command Templates**:

```python
# Instead of using a wrapper script, use direct commands:
template = ExecutionTemplate("codex exec --cd {repo} --prompt-file {prompt}")
runner = StepRunner(
    execution_template=template,
    repo_dir=repo_path,
    logs_dir=logs_path,
)
```

**Gate Evaluators**:

```python
# Combine multiple gate sources:
gate_evaluator = CompositeGateEvaluator(
    AlwaysOpenGateEvaluator(),           # Default: allow all
    FileBackedGateEvaluator(gate_file),  # External gate state
)
```

**Testing Loop-Back Logic**:

```python
# Mock runner for testing:
def mock_launch(step, **kwargs):
    launch = Mock()
    launch.process.poll = Mock(return_value=None)  # Running
    
    # Simulate gate failure on first run:
    gate_failure = step.id == "review" and launch_count == 1
    write_report(kwargs["report_path"], gate_failure=gate_failure)
    
    launch.process.poll = Mock(return_value=0)  # Finished
    return launch
```

### Error Handling

**Report Read Failures**:
- Invalid JSON: Raises `RunReportError` after 3 retries
- Missing required fields: Raises `RunReportError` immediately
- Schema validation failures: Raises `RunReportError` with validation details

**Process Failures**:
- Process exits without report: Step marked FAILED with synthetic error
- Process timeout: Handled by wrapper scripts (not orchestrator)
- Launch exceptions: Step marked FAILED, exception logged

**Loop-Back Failures**:
- Max iterations exceeded: Step marked FAILED with descriptive error
- Invalid loop target: Logged as error, step continues (should be caught by workflow validation)

## Usage Examples

### Basic Workflow Execution

```bash
python -m agent_orchestrator run \
  --repo /path/to/repo \
  --workflow workflows/dev.yaml \
  --wrapper wrappers/codex_wrapper.py \
  --max-attempts 3 \
  --max-iterations 5
```

### Resume from Checkpoint

```bash
python -m agent_orchestrator run \
  --repo /path/to/repo \
  --workflow workflows/dev.yaml \
  --wrapper wrappers/codex_wrapper.py \
  --start-at-step coding_impl
```

### Git Worktree Isolation

```bash
python -m agent_orchestrator run \
  --repo /path/to/repo \
  --workflow workflows/dev.yaml \
  --wrapper wrappers/codex_wrapper.py \
  --git-worktree \
  --git-worktree-ref main \
  --git-worktree-branch agents/feature-x
```

### Custom Environment Variables

```bash
python -m agent_orchestrator run \
  --repo /path/to/repo \
  --workflow workflows/dev.yaml \
  --wrapper wrappers/codex_wrapper.py \
  --env MODEL=claude-3-5-sonnet-20241022 \
  --env DEBUG=true \
  --issue-number 42
```

### Programmatic Usage

```python
from pathlib import Path
from agent_orchestrator.workflow import load_workflow
from agent_orchestrator.orchestrator import Orchestrator, build_default_runner
from agent_orchestrator.reporting import RunReportReader
from agent_orchestrator.state import RunStatePersister

# Load workflow
workflow = load_workflow(Path("workflows/dev.yaml"))

# Setup components
repo_dir = Path("/path/to/repo")
runner = build_default_runner(
    repo_dir=repo_dir,
    wrapper=Path("wrappers/codex_wrapper.py"),
)
report_reader = RunReportReader()
state_persister = RunStatePersister(repo_dir / ".agents" / "run_state.json")

# Run workflow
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
print(f"Workflow completed: {orchestrator.run_id}")
```

### Implementing Custom Wrappers

Wrappers must:
1. Accept standard arguments: `--run-id`, `--step-id`, `--agent`, `--prompt`, `--repo`, `--report`
2. Execute the agent with provided context
3. Write a JSON run report to `--report` path
4. Return appropriate exit code (0 for success)

```python
#!/usr/bin/env python3
import argparse
import json
import subprocess
from pathlib import Path

def main():
    parser = argparse.ArgumentParser()
    parser.add_argument("--run-id", required=True)
    parser.add_argument("--step-id", required=True)
    parser.add_argument("--agent", required=True)
    parser.add_argument("--prompt", required=True)
    parser.add_argument("--repo", required=True)
    parser.add_argument("--report", required=True)
    args = parser.parse_args()
    
    # Read prompt
    prompt_text = Path(args.prompt).read_text()
    
    # Execute agent (example: call external API)
    result = execute_agent(args.agent, prompt_text, args.repo)
    
    # Write report
    report = {
        "schema": "run_report@v0",
        "run_id": args.run_id,
        "step_id": args.step_id,
        "agent": args.agent,
        "status": "COMPLETED" if result.success else "FAILED",
        "started_at": result.started_at,
        "ended_at": result.ended_at,
        "artifacts": result.artifacts,
        "logs": result.logs,
    }
    
    Path(args.report).write_text(json.dumps(report, indent=2))
    return 0 if result.success else 1

if __name__ == "__main__":
    exit(main())
