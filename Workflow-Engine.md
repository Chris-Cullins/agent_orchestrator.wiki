### Dependency Resolution

Steps execute when **all** dependencies are satisfied:

```python
def _dependencies_satisfied(self, step: Step) -> bool:
    # All 'needs' steps must be COMPLETED or SKIPPED
    if not all(
        self._state.steps[dep].status in {StepStatus.COMPLETED, StepStatus.SKIPPED}
        for dep in step.needs
    ):
        return False
    
    # If blocked by loop-back, wait for target step to complete
    if runtime.blocked_by_loop:
        target_runtime = self._state.steps.get(runtime.blocked_by_loop)
        if not target_runtime or target_runtime.status not in {
            StepStatus.COMPLETED, StepStatus.SKIPPED
        }:
            return False
        runtime.blocked_by_loop = None
    
    return True
```

### Loop-Back Mechanism

When a step reports `gate_failure: true` and has `loop_back_to` defined:

1. **Increment Iteration**: The step's `iteration_count` is incremented
2. **Check Max Iterations**: If `iteration_count >= max_iterations`, the step fails permanently
3. **Reset Target Step**: The `loop_back_to` target is reset to `PENDING`
4. **Reset Downstream**: All steps that depend on the target are also reset to `PENDING`
5. **Requeue Source**: The step that triggered the loop-back is requeued with `blocked_by_loop` set

Example workflow definition:
```yaml
steps:
  - id: coding
    agent: coding
    prompt: prompts/coding.md
    needs: []

  - id: code_review
    agent: code_review
    prompt: prompts/review.md
    needs: [coding]
    loop_back_to: coding  # If review fails, re-run coding
```

### Artifact Propagation

When a step depends on another, artifacts are passed via environment variables:

```python
def _collect_dependency_artifacts(self, step: Step) -> dict[str, str]:
    env = {}
    for dep_id in step.needs:
        dep_runtime = self._state.steps.get(dep_id)
        if not dep_runtime or not dep_runtime.artifacts:
            continue
        
        # Individual artifacts
        for idx, artifact in enumerate(dep_runtime.artifacts):
            env[f"DEP_{dep_id.upper()}_ARTIFACT_{idx}"] = str(artifact_path)
        
        # All artifacts (comma-separated)
        env[f"DEP_{dep_id.upper()}_ARTIFACTS"] = ",".join(artifact_paths)
    
    return env
```

Example:
```bash
# If step 'planning' produces ['PLAN.md', 'tasks.yaml']
# Then step 'coding' receives:
DEP_PLANNING_ARTIFACT_0=/path/to/PLAN.md
DEP_PLANNING_ARTIFACT_1=/path/to/tasks.yaml
DEP_PLANNING_ARTIFACTS=/path/to/PLAN.md,/path/to/tasks.yaml
```

### Prompt Resolution

Prompt paths are resolved in this order:

1. **Absolute Path**: If the prompt is an absolute path and exists, use it
2. **Local Override**: Check `<repo>/.agents/prompts/<prompt_filename>` for repo-specific overrides
3. **Relative to Workflow**: Check `<workflow_dir>/<prompt>`
4. **Relative to Repo**: Check `<repo>/<prompt>`
5. **Error**: Raise `FileNotFoundError` if not found

This allows workflows to:
- Use shared prompts from a central location
- Override prompts per repository without modifying the workflow file
- Keep prompts alongside workflow definitions

## Important Functions/Classes

### load_workflow(path: Path) -> Workflow

**Location**: `workflow.py:14`

**Purpose**: Load and validate a workflow from a YAML file.

**Algorithm**:
1. Check file exists
2. Parse YAML with `yaml.safe_load()`
3. Validate `steps` list exists
4. For each step:
   - Validate it's a dictionary
   - Extract `id`, `prompt`, `agent` (required)
   - Extract optional fields: `needs`, `next_on_success`, `gates`, `loop_back_to`, `human_in_the_loop`, `metadata`
   - Create `Step` object
5. Call `_validate_edges()` to verify references
6. Return `Workflow` object

**Error Handling**:
- Raises `WorkflowLoadError` for:
  - Missing file
  - Missing or invalid `steps` list
  - Missing required fields
  - Duplicate step IDs
  - Invalid dependency references

### Orchestrator.run()

**Location**: `orchestrator.py:88`

**Purpose**: Main execution loop for workflow orchestration.

**Algorithm**:
```python
def run(self) -> None:
    self._start_notifications()
    try:
        while True:
            progress = False
            progress |= self._launch_ready_steps()
            progress |= self._collect_reports()
            progress |= self._check_manual_steps()
            
            self._persist_state()
            
            if self._all_steps_finished():
                break
            if self._has_terminal_failure():
                break
            if not progress:
                time.sleep(self._poll_interval)
    finally:
        self._cleanup_processes()
        self._persist_state()
        self._stop_notifications()
```

**Termination Conditions**:
- **Success**: All steps have status `COMPLETED` or `SKIPPED`
- **Failure**: Any step has status `FAILED` and `attempts >= max_attempts`

### StepRunner.launch()

**Location**: `runner.py:38`

**Purpose**: Launch an agent subprocess with proper environment and logging.

**Parameters**:
- `step`: Step definition from workflow
- `run_id`: Unique identifier for this workflow run
- `report_path`: Where agent should write run report
- `prompt_path`: Path to prompt file for agent
- `manual_input_path`: Optional path for human-in-the-loop input
- `extra_env`: Additional environment variables (e.g., dependency artifacts)
- `attempt`: Current attempt number (for retry logic)
- `artifacts_dir`: Directory for agent to store output artifacts
- `logs_dir`: Directory for stdout/stderr logs

**Returns**: `StepLaunch` object with process handle, paths, and metadata

**Environment Variables Set**:
- `RUN_ID`: Workflow run identifier
- `STEP_ID`: Step identifier
- `AGENT_ID`: Agent type
- `REPO_DIR`: Repository root path
- `PROMPT_PATH`: Prompt file path
- `REPORT_PATH`: Where to write run report
- `MANUAL_RESULT_PATH`: Path for manual input (if applicable)
- `STEP_ATTEMPT`: Current attempt number
- `ARTIFACTS_DIR`: Where to store artifacts
- `ISSUE_NUMBER`: GitHub issue number (if provided)
- `ISSUE_MARKDOWN_PATH`: Path to issue markdown file (auto-detected or explicit)
- `DEP_<STEP>_ARTIFACT_<N>`: Individual dependency artifacts
- `DEP_<STEP>_ARTIFACTS`: Comma-separated list of dependency artifacts

### Orchestrator._handle_loop_back()

**Location**: `orchestrator.py:385`

**Purpose**: Handle loop-back from a step to an earlier step in the workflow.

**Algorithm**:
1. Validate `to_step` exists
2. Increment `iteration_count` on the step that triggered the loop-back
3. Reset source step to `PENDING` with `blocked_by_loop` set to target
4. Find all steps between target and source (transitive dependencies)
5. Reset all identified steps to `PENDING` (preserving iteration counts)

**Example**:
```yaml
steps:
  - id: coding
    needs: []
  
  - id: code_review
    needs: [coding]
    loop_back_to: coding
  
  - id: merge
    needs: [code_review]
```

If `code_review` reports `gate_failure: true`:
1. `code_review.iteration_count += 1`
2. `code_review.status = PENDING` with `blocked_by_loop = "coding"`
3. `coding.status = PENDING`
4. `merge` is **not** reset (downstream of the loop-back source)

### RunStatePersister

**Location**: `state.py:8`

**Purpose**: Persist workflow execution state to JSON files.

**Key Methods**:

- `save(state: RunState)`: Write state to disk as formatted JSON
- `load() -> dict | None`: Load state from disk, return `None` if file doesn't exist
- `set_path(path: Path)`: Update the target file path (used for run-specific directories)

**File Format**: JSON with 2-space indentation, UTF-8 encoding

**Atomic Writes**: Current implementation writes directly to the file. For production use, consider atomic writes via temp file + rename.

## Developer Notes

### Gotchas and Edge Cases

**1. Step Status Transitions**

Only valid transitions:
```
PENDING → RUNNING → COMPLETED
PENDING → RUNNING → FAILED → PENDING (retry)
PENDING → RUNNING → WAITING_ON_HUMAN → COMPLETED
```

Invalid transition (will cause bugs):
```
COMPLETED → RUNNING  # Never reset a completed step to running directly
```

**2. Loop-Back vs. Retry**

- **Retry**: Same step re-executed due to transient failure (increments `attempts`)
- **Loop-Back**: Step and dependencies re-executed due to quality gate failure (increments `iteration_count`)

Don't confuse these counters:
```python
runtime.attempts       # Retries for transient failures
runtime.iteration_count # Loop-back iterations for quality gates
```

**3. Manual Input Path Behavior**

If `pause_for_human_input=False` (default):
- Human-in-the-loop steps complete immediately after agent finishes
- `manual_input_path` is set but not waited for

If `pause_for_human_input=True`:
- Step status changes to `WAITING_ON_HUMAN`
- Orchestrator polls for file at `manual_input_path`
- Step completes when file appears

**4. Artifact Path Resolution**

Artifacts in run reports should be **relative paths** from the repository root:
```json
{
  "artifacts": ["PLAN.md", "src/module.py"]
}
```

Not absolute paths:
```json
{
  "artifacts": ["/home/user/repo/PLAN.md"]  // Wrong!
}
```

The orchestrator constructs absolute paths when propagating to downstream steps.

**5. Prompt Path Override Priority**

Local overrides take precedence:
```
<repo>/.agents/prompts/coding.md  # Checked first
<workflow_dir>/prompts/coding.md  # Checked second
```

This allows per-repo customization without forking workflow files.

**6. Gate Evaluator Composition**

`CompositeGateEvaluator` uses **AND** logic (all must return `True`):
```python
composite = CompositeGateEvaluator(
    AlwaysOpenGateEvaluator(),
    FileBackedGateEvaluator(Path("gates.json"))
)
# Returns True only if BOTH evaluators return True
```

**7. Report Polling Timing**

The orchestrator checks for reports in `_collect_reports()` on every loop iteration. However:
- If the process is still running and the report is incomplete/invalid, it waits
- If the process has exited without a report, the step fails immediately

Agents should write reports atomically (e.g., write to temp file, then rename).

**8. State Persistence Timing**

State is persisted:
- After every loop iteration (regardless of progress)
- During shutdown (in `finally` block)

This ensures state is saved even if the orchestrator crashes.

**9. Dependency Artifacts Environment Variables**

The naming convention is strict:
```bash
DEP_<STEP_ID>_ARTIFACT_<INDEX>  # Uppercase, underscores
DEP_<STEP_ID>_ARTIFACTS         # Comma-separated list
```

Example for step `github_issue_plan`:
```bash
DEP_GITHUB_ISSUE_PLAN_ARTIFACT_0=/path/to/issue.md
DEP_GITHUB_ISSUE_PLAN_ARTIFACTS=/path/to/issue.md,/path/to/summary.json
```

**10. Blocked by Loop Clearing**

The `blocked_by_loop` field is automatically cleared in `_dependencies_satisfied()` once the target step completes. Don't manually clear it elsewhere.

### Best Practices

**1. Workflow Design**

- Keep workflows acyclic except for explicit loop-backs
- Use descriptive step IDs (e.g., `code_review` not `step3`)
- Set reasonable `max_iterations` for loop-back steps (default: 4)
- Always define `loop_back_to` for quality gate steps

**2. Error Handling**

- Agents should catch exceptions and write run reports with status `FAILED`
- Never exit without writing a run report (orchestrator will mark as failed)
- Include detailed error messages in the `logs` array

**3. Artifact Management**

- Use relative paths in run reports
- Prefix artifacts with step ID to avoid collisions (e.g., `planning__PLAN.md`)
- Store artifacts in `.agents/runs/<run_id>/artifacts/` for isolation

**4. Testing Workflows**

```bash
# Test workflow syntax
python -c "from agent_orchestrator.workflow import load_workflow; \
  from pathlib import Path; \
  load_workflow(Path('workflow.yaml'))"

# Dry-run with minimal agent
python -m agent_orchestrator.cli run \
  --repo /path/to/repo \
  --workflow workflow.yaml \
  --wrapper echo \
  --max-attempts 1
```

**5. Debugging**

```bash
# Check current state
cat .agents/runs/<run_id>/run_state.json | jq '.steps'

# View step logs
cat .agents/runs/<run_id>/logs/<run_id>__<step_id>__attempt1.log

# Check run report
cat .agents/runs/<run_id>/reports/<run_id>__<step_id>.json | jq .
```

## Usage Examples

### Loading a Workflow

```python
from pathlib import Path
from agent_orchestrator.workflow import load_workflow, WorkflowLoadError

try:
    workflow = load_workflow(Path("workflow.yaml"))
    print(f"Loaded workflow: {workflow.name}")
    print(f"Steps: {list(workflow.steps.keys())}")
    print(f"Entry steps: {workflow.entry_steps()}")
except WorkflowLoadError as e:
    print(f"Error loading workflow: {e}")
```

### Creating a Custom Runner

```python
from pathlib import Path
from agent_orchestrator.runner import ExecutionTemplate, StepRunner

# Custom command template
template = ExecutionTemplate(
    "docker run --rm -v {repo}:/repo agent-image "
    "--step {step_id} --agent {agent} --prompt {prompt}"
)

runner = StepRunner(
    execution_template=template,
    repo_dir=Path("/path/to/repo"),
    logs_dir=Path("/path/to/logs"),
    workdir=Path("/path/to/repo"),
    default_env={"AGENT_TIMEOUT": "3600"},
    default_args=["--verbose"]
)
```

### Running a Workflow

```python
import logging
from pathlib import Path
from agent_orchestrator.workflow import load_workflow
from agent_orchestrator.orchestrator import Orchestrator, build_default_runner
from agent_orchestrator.reporting import RunReportReader
from agent_orchestrator.state import RunStatePersister
from agent_orchestrator.gating import AlwaysOpenGateEvaluator

# Load workflow
workflow = load_workflow(Path("workflow.yaml"))

# Set up components
repo_dir = Path("/path/to/repo")
runner = build_default_runner(
    repo_dir=repo_dir,
    wrapper=Path("/path/to/wrapper.py")
)
report_reader = RunReportReader()
state_persister = RunStatePersister(repo_dir / ".agents" / "run_state.json")

# Create orchestrator
orchestrator = Orchestrator(
    workflow=workflow,
    workflow_root=Path("workflow.yaml").parent,
    repo_dir=repo_dir,
    report_reader=report_reader,
    state_persister=state_persister,
    runner=runner,
    gate_evaluator=AlwaysOpenGateEvaluator(),
    poll_interval=1.0,
    max_attempts=2,
    max_iterations=4,
    logger=logging.getLogger("orchestrator")
)

# Execute
orchestrator.run()
print(f"Run ID: {orchestrator.run_id}")
```

### Resuming from a Specific Step

```python
# Assuming existing state at .agents/runs/abc123/run_state.json
orchestrator = Orchestrator(
    # ... same parameters as above ...
    start_at_step="code_review"  # Resume from this step
)
orchestrator.run()
```

### Custom Gate Evaluator

```python
from agent_orchestrator.gating import GateEvaluator
from agent_orchestrator.models import Step

class CIGateEvaluator(GateEvaluator):
    def __init__(self, ci_status_file: Path):
        self.ci_status_file = ci_status_file
    
    def evaluate(self, step: Step, gate: str) -> bool:
        if gate == "ci.tests_passed":
            # Read CI status from external file
            if not self.ci_status_file.exists():
                return False
            status = self.ci_status_file.read_text().strip()
            return status == "passed"
        return True

# Use in orchestrator
gate_evaluator = CompositeGateEvaluator(
    AlwaysOpenGateEvaluator(),
    CIGateEvaluator(Path(".ci_status"))
)
```

### Workflow with Loop-Back

```yaml
# workflow.yaml
name: code_quality_pipeline
description: Iterative code review with quality gates
steps:
  - id: coding
    agent: coding
    prompt: prompts/coding.md
    needs: []
  
  - id: code_review
    agent: code_review
    prompt: prompts/review.md
    needs: [coding]
    loop_back_to: coding  # Loop back if review fails
  
  - id: merge
    agent: pr_manager
    prompt: prompts/merge.md
    needs: [code_review]
```

### Accessing Dependency Artifacts in Agent

```python
# In agent code (coding step depends on planning step)
import os

# Get all artifacts from planning step
artifacts = os.environ.get("DEP_PLANNING_ARTIFACTS", "").split(",")
plan_path = artifacts[0] if artifacts else None

# Or get specific artifact by index
plan_path = os.environ.get("DEP_PLANNING_ARTIFACT_0")

if plan_path:
    with open(plan_path, "r") as f:
        plan = f.read()
```

### State Inspection

```python
from agent_orchestrator.state import RunStatePersister
from pathlib import Path

# Load existing state
persister = RunStatePersister(Path(".agents/runs/abc123/run_state.json"))
state_dict = persister.load()

if state_dict:
    print(f"Run ID: {state_dict['run_id']}")
    print(f"Workflow: {state_dict['workflow_name']}")
    
    for step_id, step_data in state_dict['steps'].items():
        print(f"Step: {step_id}")
        print(f"  Status: {step_data['status']}")
        print(f"  Attempts: {step_data['attempts']}")
        print(f"  Iterations: {step_data['iteration_count']}")
        if step_data['last_error']:
            print(f"  Error: {step_data['last_error']}")
