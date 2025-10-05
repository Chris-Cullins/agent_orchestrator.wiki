#### `run_report_format.py` Functions

**`build_run_report_instructions(run_id, step_id, agent, started_at) -> str`**

Generates the instruction block embedded in agent prompts. Returns formatted markdown with:
- Complete JSON template with placeholders
- Guidelines for replacing placeholder content
- Examples of proper artifact and log entries
- Warning about orchestrator rejection of placeholder content

**`normalize_run_report_payload(payload: dict) -> dict`**

Validates and normalizes a run report dictionary before processing:
- Detects placeholder text in `artifacts`, `logs`, and `ended_at` fields
- Ensures at least one log entry exists
- Normalizes string lists (strips whitespace, removes empty entries)
- **Raises:** `PlaceholderContentError` if validation fails

**Placeholder Detection Functions:**
- `contains_placeholder_artifacts(values)`: Detects phrases like "list of created file paths"
- `contains_placeholder_logs(values)`: Detects "summary of what you accomplished"
- `ended_at_looks_placeholder(value)`: Detects "replace with utc timestamp"

## How It Works

### Artifact Flow Through Workflow Steps

```
┌─────────────────────────────────────────────────────────────────┐
│ Step 1: "fetch_github_issue"                                    │
│ Agent creates: .agents/runs/abc123/artifacts/gh_issue_77.md    │
│ Run report artifacts: [".agents/runs/abc123/artifacts/gh_issue_77.md"] │
└─────────────────────────────────────────────────────────────────┘
                              │
                              │ Orchestrator persists artifacts to state
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ RunState.steps["fetch_github_issue"].artifacts =               │
│   [".agents/runs/abc123/artifacts/gh_issue_77.md"]             │
└─────────────────────────────────────────────────────────────────┘
                              │
                              │ Step 2 depends on Step 1
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ Orchestrator._collect_dependency_artifacts() injects:          │
│   DEP_FETCH_GITHUB_ISSUE_ARTIFACT_0=/abs/path/gh_issue_77.md  │
│   DEP_FETCH_GITHUB_ISSUE_ARTIFACTS=/abs/path/gh_issue_77.md   │
│   ISSUE_MARKDOWN_PATH=/abs/path/gh_issue_77.md                │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ Step 2: "github_issue_plan"                                     │
│ Agent reads $ISSUE_MARKDOWN_PATH                                │
│ Agent creates: PLAN.md, tasks.yaml                             │
│ Run report artifacts: ["PLAN.md", "tasks.yaml"]                │
└─────────────────────────────────────────────────────────────────┘
```

### Run Report Lifecycle

**1. Prompt Generation (Before Step Execution)**

`Orchestrator._launch_ready_steps()` embeds instructions via `build_run_report_instructions()`:

```markdown
IMPORTANT: When you complete your task, emit a run report with real artifact details...

<<<RUN_REPORT_JSON
{
  "schema": "run_report@v0",
  "run_id": "abc123",
  ...
}
RUN_REPORT_JSON>>>
```

**2. Agent Execution**

Agent writes structured JSON to `$REPORT_PATH`:

```json
{
  "schema": "run_report@v0",
  "run_id": "abc123",
  "step_id": "fetch_github_issue",
  "agent": "github_issue_fetcher",
  "status": "COMPLETED",
  "started_at": "2025-01-15T10:00:00.000000Z",
  "ended_at": "2025-01-15T10:02:30.000000Z",
  "artifacts": [".agents/runs/abc123/artifacts/gh_issue_77.md"],
  "logs": ["Fetched GitHub issue #77", "Saved to gh_issue_77.md"],
  "metrics": {},
  "next_suggested_steps": [],
  "gate_failure": false
}
```

**3. Report Collection (`Orchestrator._collect_reports()`)**

```python
# Wait for report file to exist
if launch.report_path.exists():
    try:
        report = self._report_reader.read(launch.report_path)
    except RunReportError as exc:
        # Mark step failed if report invalid
        runtime.status = StepStatus.FAILED
        runtime.last_error = str(exc)
        return
    
    # Store artifacts in state
    runtime.artifacts = report.artifacts
    runtime.logs = report.logs
    runtime.metrics = report.metrics
    runtime.status = StepStatus.COMPLETED
```

**4. Artifact Propagation**

Next step's `_collect_dependency_artifacts()` converts stored artifact paths to environment variables:

```python
env["DEP_FETCH_GITHUB_ISSUE_ARTIFACT_0"] = "/abs/path/to/gh_issue_77.md"
env["DEP_FETCH_GITHUB_ISSUE_ARTIFACTS"] = "/abs/path/to/gh_issue_77.md,..."
```

### Special Case: GitHub Issue Artifacts

The system has special handling for GitHub issue markdown files:

**Detection Pattern:** `gh_issue_<number>.md`

**Environment Variables Injected:**
```bash
ISSUE_MARKDOWN_PATH=/abs/path/to/.agents/runs/abc123/artifacts/gh_issue_77.md
ISSUE_MARKDOWN_DIR=/abs/path/to/.agents/runs/abc123/artifacts
ISSUE_MARKDOWN_FILENAME=gh_issue_77.md
```

**Injection Points:**

1. **`StepRunner.launch()`** (`runner.py:67-106`): When `ISSUE_NUMBER` env var is set
2. **`Orchestrator._collect_dependency_artifacts()`** (`orchestrator.py:270-275`): When dependency artifacts include `gh_issue_*.md`

This allows downstream steps to reference the issue file via `$ISSUE_MARKDOWN_PATH` without knowing the exact run ID or artifact directory structure.

## Important Functions and Classes

### `RunReportReader.read()` (`reporting.py:38-76`)

**Purpose:** Parse run report JSON with retry logic for concurrent writes

**Algorithm:**
1. Attempt to read and parse JSON up to `retry_attempts` times
2. If JSON parsing fails, sleep `retry_delay` seconds and retry
3. If still invalid after all attempts, raise `RunReportError`
4. Validate against JSON schema if `schema_path` provided
5. Check for required fields: `schema`, `run_id`, `step_id`, `agent`, `status`, `started_at`, `ended_at`
6. Return populated `RunReport` object

**Why Retry Logic?**

Agents write run reports as the final action before terminating. Race conditions can occur:
- Orchestrator polls for report file existence
- File exists but is incomplete (agent still writing)
- First read attempt gets partial JSON: `{"schema": "run_report@v0", "run_id":`

The retry mechanism (default: 3 attempts, 200ms delay) handles this gracefully.

**Test Coverage:** `tests/test_reporting.py::test_reads_report_after_partial_write`

### `normalize_run_report_payload()` (`run_report_format.py:61-103`)

**Purpose:** Validate that run reports contain real content, not instructional placeholders

**Validation Rules:**

| Field | Validation |
|-------|------------|
| `artifacts` | Must not contain phrases like "list of created file paths" or "replace with relative path" |
| `logs` | Must have at least one entry; must not contain "summary of what you accomplished" |
| `ended_at` | Must not contain "replace with utc timestamp when you finish" |

**Common Rejection Scenarios:**

```python
# ❌ Rejected: Placeholder artifacts
{
  "artifacts": ["replace with relative path to each artifact"],
  "logs": ["Created files"],
  "ended_at": "2025-01-15T10:00:00.000000Z"
}
# Raises: PlaceholderContentError("placeholder artifact entries detected...")

# ❌ Rejected: Empty logs
{
  "artifacts": ["PLAN.md"],
  "logs": [],
  "ended_at": "2025-01-15T10:00:00.000000Z"
}
# Raises: PlaceholderContentError("at least one log entry is required...")

# ✅ Accepted: Real content
{
  "artifacts": ["PLAN.md", "tasks.yaml"],
  "logs": ["Created development plan in PLAN.md"],
  "ended_at": "2025-01-15T10:00:00.000000Z"
}
```

**Test Coverage:** `tests/test_run_report_format.py`

### `Orchestrator._collect_dependency_artifacts()` (`orchestrator.py:244-280`)

**Purpose:** Inject dependency artifacts as environment variables for downstream steps

**Algorithm:**

```python
def _collect_dependency_artifacts(self, step: Step) -> dict[str, str]:
    env = {}
    issue_artifact = None
    
    for dep_id in step.needs:
        dep_runtime = self._state.steps[dep_id]
        
        for idx, artifact in enumerate(dep_runtime.artifacts):
            # Convert relative paths to absolute
            artifact_path = (self._repo_dir / artifact).resolve()
            
            # Individual artifact: DEP_<STEP_ID>_ARTIFACT_<INDEX>
            env[f"DEP_{dep_id.upper()}_ARTIFACT_{idx}"] = str(artifact_path)
            
            # Track first issue artifact
            if artifact_path.name.startswith("gh_issue_"):
                issue_artifact = artifact_path
        
        # All artifacts: DEP_<STEP_ID>_ARTIFACTS (comma-separated)
        if dep_runtime.artifacts:
            env[f"DEP_{dep_id.upper()}_ARTIFACTS"] = ",".join(paths)
    
    # Special handling for GitHub issues
    if issue_artifact:
        env["ISSUE_MARKDOWN_PATH"] = str(issue_artifact)
        env["ISSUE_MARKDOWN_DIR"] = str(issue_artifact.parent)
        env["ISSUE_MARKDOWN_FILENAME"] = issue_artifact.name
    
    return env
```

**Example Output:**

Given:
- Step `planning` depends on `fetch_github_issue`
- `fetch_github_issue` produced: `[".agents/runs/abc123/artifacts/gh_issue_77.md"]`

Generated environment:
```python
{
    "DEP_FETCH_GITHUB_ISSUE_ARTIFACT_0": "/abs/path/.agents/runs/abc123/artifacts/gh_issue_77.md",
    "DEP_FETCH_GITHUB_ISSUE_ARTIFACTS": "/abs/path/.agents/runs/abc123/artifacts/gh_issue_77.md",
    "ISSUE_MARKDOWN_PATH": "/abs/path/.agents/runs/abc123/artifacts/gh_issue_77.md",
    "ISSUE_MARKDOWN_DIR": "/abs/path/.agents/runs/abc123/artifacts",
    "ISSUE_MARKDOWN_FILENAME": "gh_issue_77.md"
}
```

**Test Coverage:** `tests/test_issue_artifact_flow.py::test_planner_receives_issue_artifact_path`

### `StepRunner.launch()` (`runner.py:39-106`)

**Purpose:** Execute agent subprocess with full environment setup including artifact directories

**Key Environment Variables Injected:**

| Variable | Value | Purpose |
|----------|-------|---------|
| `RUN_ID` | `abc123` | Unique workflow run identifier |
| `STEP_ID` | `fetch_github_issue` | Current step identifier |
| `AGENT_ID` | `github_issue_fetcher` | Agent name |
| `REPO_DIR` | `/abs/path/to/repo` | Target repository root |
| `PROMPT_PATH` | `/abs/path/to/prompt.md` | Step prompt file |
| `REPORT_PATH` | `/abs/path/to/report.json` | Where agent writes run report |
| `ARTIFACTS_DIR` | `/abs/path/.agents/runs/abc123/artifacts` | **Where agent should write artifacts** |
| `ISSUE_NUMBER` | `77` (if set) | GitHub issue number |
| `ISSUE_MARKDOWN_PATH` | `/abs/path/gh_issue_77.md` (if applicable) | Issue artifact location |

**Artifact Directory Creation:**

```python
artifacts_dir = env.get("ARTIFACTS_DIR")
if not artifacts_dir:
    artifacts_dir = self._repo_dir / ".agents" / "artifacts"

env["ARTIFACTS_DIR"] = str(artifacts_dir)
```

Agents should write outputs to `$ARTIFACTS_DIR` and report paths relative to `$REPO_DIR`.

**Test Coverage:** `tests/test_issue_artifact_flow.py::test_step_runner_injects_issue_markdown_env`

## Developer Notes

### Artifact Path Conventions

**Critical Rule:** Artifacts in run reports must be **relative to the repository root**, not absolute paths.

```python
# ✅ Correct
{
  "artifacts": [".agents/runs/abc123/artifacts/gh_issue_77.md", "PLAN.md"]
}

# ❌ Wrong
{
  "artifacts": ["/home/user/repo/.agents/runs/abc123/artifacts/gh_issue_77.md"]
}
```

**Why?** Relative paths allow:
- State files to be portable across machines
- Repository clones to work in different directories
- Easier debugging and testing

**Path Resolution Flow:**

1. Agent writes to `$ARTIFACTS_DIR/gh_issue_77.md` (absolute)
2. Agent records in report: `.agents/runs/abc123/artifacts/gh_issue_77.md` (relative to repo)
3. Orchestrator stores: `.agents/runs/abc123/artifacts/gh_issue_77.md` (in state)
4. Next step receives: `/abs/repo/.agents/runs/abc123/artifacts/gh_issue_77.md` (absolute via env var)

### Placeholder Detection Edge Cases

The placeholder detection uses **substring matching** on lowercased, joined values:

```python
# These all trigger placeholder detection:
["list", "of", "created", "file", "paths"]  # Individual words match phrase
["list of created file paths"]              # Exact match
["Here is a list of created file paths"]    # Contains phrase

# This does NOT trigger detection:
["files.txt", "paths.yaml"]                 # No matching phrases
```

**Testing Tip:** To validate placeholder detection logic:

```python
from agent_orchestrator.run_report_format import contains_placeholder_artifacts

# Test your artifact list
artifacts = ["my_file.md", "another.txt"]
assert not contains_placeholder_artifacts(artifacts)
```

### Run Report Retry Logic Tuning

Default retry settings (3 attempts, 200ms delay) handle most agent writes. Adjust for:

**Slower File Systems (e.g., network mounts):**
```python
reader = RunReportReader(retry_attempts=5, retry_delay=0.5)
```

**High-Throughput Orchestration (minimize wait times):**
```python
reader = RunReportReader(retry_attempts=2, retry_delay=0.1)
```

**Testing (fail fast):**
```python
reader = RunReportReader(retry_attempts=1, retry_delay=0.0)
```

### GitHub Issue Artifact Special Handling

The system assumes **one primary issue artifact per dependency chain**:

```python
# Only the FIRST gh_issue_*.md found is set in ISSUE_MARKDOWN_PATH
if issue_artifact is None and artifact_path.name.startswith("gh_issue_"):
    issue_artifact = artifact_path
```

**Multi-Issue Workflows:** If multiple steps produce GitHub issue artifacts, only the first encountered (in dependency order) gets the special env vars. Other issues are still available via `DEP_<STEP_ID>_ARTIFACT_<INDEX>`.

**Filename Pattern:** The pattern `gh_issue_<number>.md` is detected by:
- `startswith("gh_issue_")`
- `suffix == ".md"`

Variants like `github_issue_77.md` or `gh_issue_77.txt` will **not** trigger special handling.

### Schema Validation (Optional Dependency)

Run report schema validation requires `jsonschema`:

```python
pip install jsonschema

reader = RunReportReader(schema_path=Path("schemas/run_report.json"))
```

If `jsonschema` is not installed and `schema_path` is provided, initialization raises:
```python
RunReportError("jsonschema must be installed to validate run reports")
```

**Best Practice:** Use schema validation in CI/test environments, skip in production for faster execution.

### Metrics Field Usage

The `metrics` field accepts arbitrary key-value pairs but stores all values as **strings**:

```python
# Agent writes
{
  "metrics": {
    "test_coverage": 87.5,      # Number
    "files_changed": 12,        # Integer
    "duration": "5m 30s"        # String
  }
}

# Orchestrator stores (after serialization)
{
  "metrics": {
    "test_coverage": "87.5",
    "files_changed": "12",
    "duration": "5m 30s"
  }
}
```

Downstream consumers must parse numeric values from strings.

## Usage Examples

### Example 1: Basic Artifact Flow (Two-Step Workflow)

**Workflow Definition:**
```yaml
name: simple_pipeline
steps:
  - id: fetch_data
    agent: data_fetcher
    prompt: prompts/fetch.md
  
  - id: process_data
    agent: data_processor
    prompt: prompts/process.md
    needs: [fetch_data]
```

**Step 1 Agent Output:**
```json
{
  "schema": "run_report@v0",
  "run_id": "xyz789",
  "step_id": "fetch_data",
  "agent": "data_fetcher",
  "status": "COMPLETED",
  "started_at": "2025-01-15T10:00:00.000000Z",
  "ended_at": "2025-01-15T10:01:30.000000Z",
  "artifacts": [".agents/runs/xyz789/artifacts/raw_data.json"],
  "logs": ["Fetched 1,234 records from API", "Saved to raw_data.json"],
  "metrics": {"record_count": "1234"},
  "next_suggested_steps": [],
  "gate_failure": false
}
```

**Step 2 Environment (Injected by Orchestrator):**
```bash
DEP_FETCH_DATA_ARTIFACT_0=/abs/path/.agents/runs/xyz789/artifacts/raw_data.json
DEP_FETCH_DATA_ARTIFACTS=/abs/path/.agents/runs/xyz789/artifacts/raw_data.json
```

**Step 2 Agent Usage:**
```python
import os
import json

input_file = os.environ["DEP_FETCH_DATA_ARTIFACT_0"]
with open(input_file) as f:
    data = json.load(f)

# Process data...
```

### Example 2: GitHub Issue Workflow

**Workflow Definition:**
```yaml
name: github_issue_pipeline
steps:
  - id: fetch_issue
    agent: github_issue_fetcher
    prompt: prompts/fetch_issue.md
  
  - id: plan
    agent: dev_architect
    prompt: prompts/plan.md
    needs: [fetch_issue]
  
  - id: implement
    agent: dev_coder
    prompt: prompts/code.md
    needs: [plan]
```

**Execution:**
```bash
# Set issue number before running
export ISSUE_NUMBER=77
python -m agent_orchestrator.cli run \
  --repo /path/to/repo \
  --workflow github_issue_pipeline.yaml \
  --wrapper wrapper.py
```

**Step 1 (fetch_issue) Run Report:**
```json
{
  "artifacts": [".agents/runs/abc123/artifacts/gh_issue_77.md"],
  "logs": ["Fetched GitHub issue #77", "Title: Add user authentication"]
}
```

**Step 2 (plan) Environment:**
```bash
DEP_FETCH_ISSUE_ARTIFACT_0=/abs/path/.agents/runs/abc123/artifacts/gh_issue_77.md
DEP_FETCH_ISSUE_ARTIFACTS=/abs/path/.agents/runs/abc123/artifacts/gh_issue_77.md
ISSUE_MARKDOWN_PATH=/abs/path/.agents/runs/abc123/artifacts/gh_issue_77.md
ISSUE_MARKDOWN_DIR=/abs/path/.agents/runs/abc123/artifacts
ISSUE_MARKDOWN_FILENAME=gh_issue_77.md
```

**Step 2 Agent Usage:**
```python
import os

# Read issue content (all equivalent)
issue_path = os.environ["ISSUE_MARKDOWN_PATH"]
issue_path = os.environ["DEP_FETCH_ISSUE_ARTIFACT_0"]

with open(issue_path) as f:
    issue_content = f.read()

# Create plan referencing issue
plan = f"# Implementation Plan\n\nBased on: {issue_content}\n..."
```

**Step 3 (implement) Environment:**
```bash
# Plan artifacts
DEP_PLAN_ARTIFACT_0=/abs/path/PLAN.md
DEP_PLAN_ARTIFACT_1=/abs/path/tasks.yaml
DEP_PLAN_ARTIFACTS=/abs/path/PLAN.md,/abs/path/tasks.yaml

# Issue artifact still available (transitive dependency)
DEP_FETCH_ISSUE_ARTIFACT_0=/abs/path/.agents/runs/abc123/artifacts/gh_issue_77.md
ISSUE_MARKDOWN_PATH=/abs/path/.agents/runs/abc123/artifacts/gh_issue_77.md
```

### Example 3: Custom Run Report Reader

**Scenario:** Add custom validation beyond placeholder detection

```python
from pathlib import Path
from agent_orchestrator.reporting import RunReportReader, RunReportError

class StrictRunReportReader(RunReportReader):
    def read(self, path: Path):
        report = super().read(path)
        
        # Custom validation: require at least 2 log entries
        if len(report.logs) < 2:
            raise RunReportError(
                f"Step {report.step_id} must provide at least 2 log entries, got {len(report.logs)}"
            )
        
        # Custom validation: artifacts must exist on disk
        for artifact in report.artifacts:
            artifact_path = path.parent.parent.parent / artifact  # Adjust for your structure
            if not artifact_path.exists():
                raise RunReportError(
                    f"Step {report.step_id} reported artifact {artifact} that does not exist"
                )
        
        return report

# Use in orchestrator
from agent_orchestrator.orchestrator import Orchestrator

reader = StrictRunReportReader(retry_attempts=3, retry_delay=0.2)
orchestrator = Orchestrator(
    workflow=workflow,
    report_reader=reader,
    # ... other params
)
```

### Example 4: Debugging Artifact Paths

**Problem:** Downstream step cannot find artifact file

**Debugging Script:**
```python
import json
import os
from pathlib import Path

# Load state file
state_path = Path(".agents/runs/abc123/run_state.json")
with open(state_path) as f:
    state = json.load(f)

# Inspect step artifacts
step_id = "fetch_github_issue"
step_state = state["steps"][step_id]
print(f"Step: {step_id}")
print(f"Status: {step_state['status']}")
print(f"Artifacts: {step_state['artifacts']}")

# Verify files exist
repo_dir = Path(state["repo_dir"])
for artifact in step_state["artifacts"]:
    artifact_path = repo_dir / artifact
    exists = artifact_path.exists()
    print(f"  {artifact}: {'✓' if exists else '✗'} ({artifact_path})")

# Check environment variables
print("\nEnvironment variables for dependent step:")
for key, value in os.environ.items():
    if key.startswith("DEP_") or key.startswith("ISSUE_"):
        print(f"  {key}={value}")
