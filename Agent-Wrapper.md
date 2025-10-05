## Key Components

### claude_wrapper.py

Wraps the Claude CLI tool to execute AI agent tasks.

**Command Structure:**
```bash
claude --print --model sonnet --dangerously-skip-permissions --add-dir <repo> [prompt]
```

**Key Features:**
- Passes enhanced prompt via stdin
- Uses `--print` mode for non-interactive execution
- Configurable model selection (default: sonnet)
- Automatic permission bypass for automation
- Repository directory access via `--add-dir`

### codex_wrapper.py

Wraps the Codex exec command for AI agent tasks.

**Command Structure:**
```bash
codex exec --dangerously-bypass-approvals-and-sandbox --cd <repo> <prompt>
```

**Key Features:**
- Prompt passed as command argument
- Automatic approval bypass for unattended execution
- Working directory control via `--cd`

### Common Wrapper Architecture

Both wrappers share a common implementation pattern:

1. **Argument Parsing** - Standard orchestrator interface
2. **Command Building** - Tool-specific command construction
3. **Prompt Enhancement** - Inject context and run report instructions
4. **Process Execution** - Subprocess management with timeout
5. **Report Extraction** - Parse or synthesize run reports
6. **Report Emission** - Write reports to file and stdout

## How It Works

### 1. Wrapper Invocation

The orchestrator launches wrappers via `StepRunner.launch()`:

```python
# runner.py - ExecutionTemplate builds command
template = ExecutionTemplate(
    "{python} {wrapper} --run-id {run_id} --step-id {step_id} "
    "--agent {agent} --prompt {prompt} --repo {repo} --report {report}"
)
command = template.build(context)
```

### 2. Prompt Enhancement

Wrappers enhance the base prompt with context:

```python
enhanced_prompt = f"""You are an AI agent named "{agent}" working on a software development task.

Repository: {repo}
Run ID: {run_id}
Step ID: {step_id}

Your task instructions:
{prompt_content}

{build_run_report_instructions(...)}

Please proceed with the task and ensure you include the run report at the end.
"""
```

### 3. Process Execution

Wrappers execute the agent tool with:
- Enhanced environment variables (RUN_ID, STEP_ID, etc.)
- Timeout protection
- Output capture (stdout/stderr)
- Return code monitoring

```python
result = subprocess.run(
    command,
    input=enhanced_prompt,  # or as argument
    capture_output=True,
    text=True,
    env=env,
    cwd=cwd,
    timeout=args.timeout,
    check=False,
)
```

### 4. Report Extraction

Wrappers attempt to extract run reports from agent output:

```python
def extract_run_report(text: str) -> Optional[dict[str, Any]]:
    """Extract run report between special markers."""
    start = text.rfind(RUN_REPORT_START)
    end = text.rfind(RUN_REPORT_END)
    if start == -1 or end == -1 or end <= start:
        return None
    payload = text[start + len(RUN_REPORT_START) : end].strip()
    return json.loads(payload)
```

### 5. Report Synthesis

When agents don't provide reports, wrappers synthesize them:

```python
def synthesize_report(...) -> dict[str, Any]:
    """Create synthetic report from process results."""
    return {
        "schema": "run_report@v0",
        "run_id": run_id,
        "step_id": step_id,
        "agent": agent,
        "status": status,  # COMPLETED or FAILED
        "started_at": started_at,
        "ended_at": utc_now(),
        "artifacts": detect_artifacts(),
        "metrics": {"duration_ms": duration_ms},
        "logs": combined_logs[-20:],
        "next_suggested_steps": [],
    }
```

### 6. Artifact Detection

Synthetic reports include automatic artifact detection:

```python
# Look for common artifact patterns
for pattern in ["PLAN.md", "backlog/*.md", ".agents/**/*.json", "CHANGELOG.md"]:
    for file_path in repo_path.glob(pattern):
        if file_path.is_file():
            artifacts.append(str(file_path.relative_to(repo_path)))
```

## Important Functions & Classes

### parse_args()

```python
def parse_args(argv: Optional[list[str]] = None) -> tuple[argparse.Namespace, list[str]]
```

Parses wrapper command-line arguments with two-phase parsing:
- **Known args**: Standard orchestrator interface (`--run-id`, `--step-id`, etc.)
- **Forwarded args**: Tool-specific arguments passed through to the agent CLI

**Standard Arguments:**
- `--run-id`: Orchestrator run identifier
- `--step-id`: Workflow step identifier
- `--agent`: Agent name/type
- `--prompt`: Path to prompt file
- `--repo`: Repository directory path
- `--report`: Output report file path
- `--timeout`: Maximum execution time (default: 3600s)
- `--working-dir`: Override working directory
- `--model`: (Claude only) Model selection

### build_*_command()

```python
def build_claude_command(args, forwarded, started_at) -> tuple[list[str], str]
def build_codex_command(args, forwarded, started_at) -> tuple[list[str], str]
```

Constructs the agent-specific command and enhanced prompt:

1. Reads prompt file
2. Replaces `{run_id}` placeholder
3. Enhances with context and instructions
4. Builds tool-specific command array
5. Returns command and prompt

### extract_run_report()

```python
def extract_run_report(text: str) -> Optional[dict[str, Any]]
```

Extracts run report JSON from agent output using markers:
- `<<<RUN_REPORT_START>>>` ... `<<<RUN_REPORT_END>>>`
- Uses `rfind()` to get last occurrence (handles multiple markers)
- Returns None if markers missing or JSON invalid

### synthesize_report()

```python
def synthesize_report(
    run_id: str,
    step_id: str,
    agent: str,
    status: str,
    started_at: str,
    logs: list[str],
    duration_ms: int,
    artifacts: Optional[list[str]] = None,
) -> dict[str, Any]
```

Creates fallback report when agent doesn't provide one:
- Derives status from process return code (0 = COMPLETED, else FAILED)
- Captures last 20 log lines
- Attempts artifact detection
- Includes execution metrics

### _emit_report()

```python
def _emit_report(report: dict[str, Any], path: Path) -> None
```

Outputs run report to both:
1. **stdout**: Between markers for orchestrator parsing
2. **File**: JSON file at specified path

### main()

```python
def main(argv: Optional[list[str]] = None) -> int
```

Main entry point coordinating the wrapper lifecycle:

1. Parse arguments
2. Create report directory
3. Build command and prompt
4. Set up environment variables
5. Execute agent process
6. Handle timeout/failure
7. Extract or synthesize report
8. Validate report (placeholder check)
9. Emit report
10. Return agent exit code

## Environment Variables

Wrappers inject these environment variables for agent access:

| Variable | Description |
|----------|-------------|
| `RUN_ID` | Orchestrator run identifier |
| `STEP_ID` | Current workflow step ID |
| `AGENT_ID` | Agent name/identifier |
| `REPO_DIR` | Repository directory path |
| `PROMPT_PATH` | Path to prompt file |
| `REPORT_PATH` | Expected report output path |

## Integration with Orchestrator

### StepRunner

The `StepRunner` class in `runner.py` provides the wrapper invocation mechanism:

```python
class StepRunner:
    def launch(self, step: Step, run_id: str, ...) -> StepLaunch:
        """Launch a step using the configured execution template."""
        context = {
            "repo": self._repo_dir,
            "step_id": step.id,
            "agent": step.agent,
            "prompt": prompt_path,
            "report": report_path,
            "run_id": run_id,
            "attempt": attempt,
        }
        command = self._template.build(context)
        
        # Execute as subprocess
        process = subprocess.Popen(command, ...)
        return StepLaunch(...)
```

### ExecutionTemplate

Provides flexible command construction:

```python
class ExecutionTemplate:
    def __init__(self, template: str):
        self.template = template  # e.g., "{python} {wrapper} --run-id {run_id} ..."
    
    def build(self, context: dict[str, object]) -> list[str]:
        """Render template and split into command array."""
        rendered = self.template.format(**{k: str(v) for k, v in context.items()})
        return shlex.split(rendered)
```

## Developer Notes

### Placeholder Content Rejection

Wrappers validate that run reports don't contain placeholder content:

```python
try:
    report_payload = normalize_run_report_payload(report_payload)
except PlaceholderContentError as exc:
    # Reject report and synthesize failure
    report_payload = synthesize_report(status="FAILED", ...)
    return 1
```

**Common Placeholders to Avoid:**
- `[TODO]`, `TODO:`, `FIXME:`
- `[placeholder]`, `<placeholder>`
- `[Add ...]`, `[Update ...]`
- See `run_report_format.py` for complete list

### Timeout Handling

Both wrappers implement timeout protection:

```python
try:
    result = subprocess.run(command, timeout=args.timeout, ...)
except subprocess.TimeoutExpired as exc:
    logs = [f"Agent timed out after {args.timeout}s", str(exc)]
    report = synthesize_report(status="FAILED", logs=logs, ...)
    _emit_report(report, report_path)
    return 1
```

**Default Timeout:** 3600 seconds (1 hour)

### Output Handling

Wrappers forward agent output to orchestrator streams:

```python
# Output results
if result.stdout:
    sys.stdout.write(result.stdout)
if result.stderr:
    sys.stderr.write(result.stderr)
```

This ensures agent output appears in orchestrator logs while still capturing it for report synthesis.

### Report Path Management

Reports are written to run-specific directories:

```
.agents/
  runs/
    <run-id>/
      reports/
        <run-id>__<step-id>.json
      logs/
        <run-id>__<step-id>__attempt<N>.log
```

### Prompt File Resolution

Prompt paths support multiple resolution strategies (handled by orchestrator):

1. Absolute path if exists
2. Local override: `<repo>/.agents/prompts/<filename>`
3. Relative to workflow file
4. Relative to repository root

### Return Code Convention

Wrapper exit codes indicate step outcome:
- **0**: Step completed successfully (report status may still be FAILED)
- **1**: Wrapper-level failure (timeout, missing prompt, invalid report)

The orchestrator examines the run report status field for actual step success/failure.

## Usage Examples

### Running Claude Wrapper Directly

```bash
python -m agent_orchestrator.wrappers.claude_wrapper \
  --run-id abc123 \
  --step-id step1 \
  --agent code-reviewer \
  --prompt prompts/review.md \
  --repo /path/to/repo \
  --report /path/to/report.json \
  --model sonnet \
  --timeout 1800
```

### Running Codex Wrapper Directly

```bash
python -m agent_orchestrator.wrappers.codex_wrapper \
  --run-id abc123 \
  --step-id step2 \
  --agent code-writer \
  --prompt prompts/implement.md \
  --repo /path/to/repo \
  --report /path/to/report.json \
  --timeout 3600
```

### Configuring Wrapper in Orchestrator

Using default wrapper:

```bash
agent-orchestrator run \
  --repo /path/to/repo \
  --workflow workflow.yaml \
  --wrapper src/agent_orchestrator/wrappers/claude_wrapper.py \
  --wrapper-arg --model \
  --wrapper-arg opus
```

Using custom execution template:

```bash
agent-orchestrator run \
  --repo /path/to/repo \
  --workflow workflow.yaml \
  --command-template "python wrapper.py --run-id {run_id} --step-id {step_id} --agent {agent} --prompt {prompt} --repo {repo} --report {report}"
```

### Creating a Custom Wrapper

To integrate a new agent tool:

1. **Copy template** from `claude_wrapper.py` or `codex_wrapper.py`
2. **Implement `build_*_command()`** for your tool's CLI
3. **Configure prompt passing** (stdin, argument, or file)
4. **Test report extraction** or rely on synthesis
5. **Update execution template** in orchestrator configuration

**Minimal wrapper structure:**

```python
def main(argv: Optional[list[str]] = None) -> int:
    args, forwarded = parse_args(argv)
    started_at = utc_now()
    
    # Build tool-specific command
    command, prompt = build_mytool_command(args, forwarded, started_at)
    
    # Execute
    result = subprocess.run(command, timeout=args.timeout, ...)
    
    # Extract or synthesize report
    report = extract_run_report(result.stdout) or synthesize_report(...)
    
    # Emit report
    _emit_report(report, Path(args.report))
    return result.returncode
```

## Best Practices

### 1. Preserve Agent Output

Always forward stdout/stderr to maintain observability:

```python
if result.stdout:
    sys.stdout.write(result.stdout)
if result.stderr:
    sys.stderr.write(result.stderr)
```

### 2. Defensive Report Synthesis

Assume agents may not produce valid reports:

```python
report_payload = extract_run_report(result.stdout or "")
if report_payload is None:
    report_payload = synthesize_report(...)
```

### 3. Timeout Protection

Always use timeout to prevent hung processes:

```python
result = subprocess.run(command, timeout=args.timeout, check=False)
```

### 4. Environment Variable Injection

Provide context through environment:

```python
env = os.environ.copy()
env.update({
    "RUN_ID": args.run_id,
    "STEP_ID": args.step_id,
    "AGENT_ID": args.agent,
    # ... additional context
})
```

### 5. Log Truncation

Limit log size in synthetic reports:

```python
logs=combined_logs[-20:] if combined_logs else [default_message]
