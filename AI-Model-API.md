### Prompt Enhancement

Both wrappers enhance raw prompts with orchestration context:

```python
enhanced_prompt = f"""You are an AI agent named "{args.agent}" working on a software development task.

Repository: {args.repo}
Run ID: {args.run_id}
Step ID: {args.step_id}

Your task instructions:
{prompt_content}

{build_run_report_instructions(...)}

Please proceed with the task and ensure you include the run report at the end.
"""
```

This provides the AI agent with:
- Identity and role information
- Repository context
- Traceability identifiers
- Instructions for generating run reports

### Run Report Extraction

Wrappers search for reports embedded in stdout between markers:

```python
RUN_REPORT_START = "=== RUN REPORT ==="
RUN_REPORT_END   = "=== END RUN REPORT ==="
```

If no valid report is found, a synthetic report is generated with:
- Execution status inferred from exit code
- Combined stdout/stderr as logs (last 20 lines)
- Detected artifacts via glob patterns
- Duration metrics

### Environment Variables

Both wrappers inject standard environment variables for agent use:

| Variable | Description |
|----------|-------------|
| `RUN_ID` | Unique identifier for this workflow run |
| `STEP_ID` | Identifier for the current step |
| `AGENT_ID` | Name of the agent being executed |
| `REPO_DIR` | Absolute path to repository root |
| `PROMPT_PATH` | Path to the prompt file |
| `REPORT_PATH` | Path where run report should be written |
| `MANUAL_RESULT_PATH` | Path for human-in-the-loop input (if applicable) |
| `STEP_ATTEMPT` | Current attempt number |
| `ARTIFACTS_DIR` | Directory for storing artifacts |

## Important Functions/Classes

### `parse_args(argv: Optional[list[str]]) -> tuple[argparse.Namespace, list[str]]`

Parses command-line arguments required by the orchestrator and returns both known args and any forwarded arguments for the underlying CLI.

**Required Arguments:**
- `--run-id`: Workflow run identifier
- `--step-id`: Step identifier
- `--agent`: Agent name
- `--prompt`: Path to prompt file
- `--repo`: Repository directory
- `--report`: Path for output report

**Optional Arguments:**
- `--claude-bin` / `--codex-bin`: Path to CLI binary (defaults to env var or "claude"/"codex")
- `--timeout`: Maximum execution time in seconds (default: 3600)
- `--working-dir`: Override working directory (defaults to repo)
- `--model`: Claude model to use (Claude wrapper only, default: "sonnet")

**Returns:** `(parsed_args, forwarded_args)` where forwarded args are passed to the underlying CLI

---

### `build_claude_command(args, forwarded, started_at) -> tuple[list[str], str]`
### `build_codex_command(args, forwarded, started_at) -> tuple[list[str], str]`

Constructs the CLI command and enhanced prompt content.

**Process:**
1. Read prompt file from `args.prompt`
2. Replace `{run_id}` placeholder with actual run ID
3. Enhance prompt with agent context and run report instructions
4. Build command array with appropriate CLI flags

**Claude Command Structure:**
```bash
claude --print --model sonnet --dangerously-skip-permissions --add-dir /repo [forwarded_args]
```

**Codex Command Structure:**
```bash
codex exec --dangerously-bypass-approvals-and-sandbox --cd /repo [forwarded_args] [prompt]
```

**Returns:** `(command_list, enhanced_prompt)`

---

### `extract_run_report(text: str) -> Optional[dict[str, Any]]`

Extracts run report JSON from AI agent output.

**Algorithm:**
1. Search for `RUN_REPORT_START` marker (from end of text)
2. Search for `RUN_REPORT_END` marker (from end of text)
3. Extract JSON payload between markers
4. Parse and return as dictionary

**Returns:** Parsed report dictionary or `None` if not found/invalid

**Note:** Uses `rfind()` to get the last occurrence, in case the AI output contains multiple markdown blocks with similar markers.

---

### `synthesize_report(...) -> dict[str, Any]`

Creates a synthetic run report when the AI agent fails to provide one.

**Fields Populated:**
- `schema`: Always "run_report@v0"
- `run_id`, `step_id`, `agent`: From arguments
- `status`: Provided status ("COMPLETED" or "FAILED")
- `started_at`, `ended_at`: Timestamp strings
- `artifacts`: Provided list or empty
- `metrics`: Contains `duration_ms`
- `logs`: Provided log lines
- `next_suggested_steps`: Empty list

**Artifact Detection:**
If artifacts list is not provided, attempts to detect common patterns:
- `PLAN.md`
- `backlog/*.md`
- `.agents/**/*.json`
- `CHANGELOG.md`

---

### `main(argv: Optional[list[str]]) -> int`

Main entry point for the wrapper. Orchestrates the entire execution flow.

**Flow:**
1. Parse arguments
2. Create report directory
3. Build command and enhanced prompt
4. Set up environment variables
5. Execute subprocess with timeout
6. Capture stdout/stderr
7. Extract or synthesize run report
8. Validate report for placeholder content
9. Emit report to stdout and file
10. Return process exit code

**Timeout Handling:**
- Catches `subprocess.TimeoutExpired`
- Creates failed report with timeout message
- Returns exit code 1

**Report Validation:**
- Normalizes report via `normalize_run_report_payload()`
- Catches `PlaceholderContentError` for incomplete reports
- Creates failed report if placeholders detected
- Returns exit code 1 on validation failure

**Report Emission:**
- Prints to stdout with markers for orchestrator parsing
- Writes JSON file to `args.report` path
- Ensures both outputs are synchronized

---

### `_emit_report(report: dict[str, Any], path: Path) -> None`

Emits the run report to both stdout and file system.

**Stdout Format:**
```
=== RUN REPORT ===
{
  "schema": "run_report@v0",
  ...
}
=== END RUN REPORT ===
```

**File Format:** Same JSON, written to specified path with UTF-8 encoding and 2-space indentation.

## Developer Notes

### Gotchas and Best Practices

1. **Prompt File Encoding**: Always use UTF-8 encoding when reading prompt files. Both wrappers explicitly specify `encoding='utf-8'`.

2. **Placeholder Content**: Run reports are validated for placeholder content (e.g., "TODO", "FIXME"). If an agent returns a report with placeholders, the wrapper will reject it and mark the step as failed.

3. **Exit Code Handling**: Wrappers use `check=False` in `subprocess.run()` to capture non-zero exit codes without raising exceptions. This allows proper report generation even on failure.

4. **Timeout Considerations**: Default timeout is 1 hour (3600s). For long-running tasks, consider increasing via `--timeout` flag. Timeout expiration results in process termination and failed status.

5. **Artifact Path Resolution**: Synthetic artifact detection uses glob patterns relative to the repository root. Artifacts are stored as relative paths in reports.

6. **Environment Variable Propagation**: Wrappers inherit the parent process environment and add orchestration-specific variables. Be aware that any environment variables set before wrapper invocation will be available to the AI agent.

7. **Working Directory**: Both wrappers default to using the repository directory as the working directory unless overridden via `--working-dir`. This ensures AI agents operate within the repo context.

8. **Report Path Creation**: Wrappers create parent directories for the report path if they don't exist, preventing failures due to missing directories.

9. **Log Truncation**: When synthesizing reports, only the last 20 log lines are included to prevent report bloat. Full logs are available in the step log file.

10. **Permission Bypasses**: Both wrappers use "dangerous" flags to bypass safety checks:
    - Claude: `--dangerously-skip-permissions`
    - Codex: `--dangerously-bypass-approvals-and-sandbox`
    
    These are necessary for automation but should only be used in trusted environments.

### Testing Considerations

- **Mocking Subprocess**: Tests should mock `subprocess.run()` to avoid executing real CLI tools
- **File System Operations**: Use temporary directories for test artifacts
- **Timeout Testing**: Use small timeout values (e.g., 0.1s) in tests to avoid slow tests
- **Report Validation**: Test both valid and invalid report formats
- **Environment Isolation**: Tests should not rely on or pollute environment variables

### Extending with New Model Wrappers

To add a new AI model wrapper:

1. **Copy Template**: Start with either `claude_wrapper.py` or `codex_wrapper.py`
2. **Update Command Building**: Modify `build_*_command()` to match the new CLI interface
3. **Adjust Flags**: Update CLI flags for non-interactive mode, permissions, etc.
4. **Test Thoroughly**: Ensure report extraction and synthesis work correctly
5. **Document Differences**: Add notes about model-specific behavior or limitations

**Required Interface:**
- Accept orchestrator arguments (`--run-id`, `--step-id`, etc.)
- Enhance prompts with orchestration context
- Execute AI model CLI
- Extract or synthesize run reports
- Emit reports in standard format
- Return appropriate exit codes

## Usage Examples

### Running Claude Wrapper Manually

```bash
python -m agent_orchestrator.wrappers.claude_wrapper \
  --run-id abc123 \
  --step-id plan \
  --agent planner \
  --prompt /path/to/prompt.md \
  --repo /path/to/repo \
  --report /path/to/report.json \
  --model sonnet \
  --timeout 1800
```

### Running Codex Wrapper Manually

```bash
python -m agent_orchestrator.wrappers.codex_wrapper \
  --run-id abc123 \
  --step-id code \
  --agent coder \
  --prompt /path/to/prompt.md \
  --repo /path/to/repo \
  --report /path/to/report.json \
  --timeout 3600
```

### Integration with Orchestrator

The orchestrator uses these wrappers via `StepRunner` with `ExecutionTemplate`:

```python
from agent_orchestrator.runner import StepRunner, ExecutionTemplate

# Define wrapper execution template
template = ExecutionTemplate(
    "{python} {wrapper} --run-id {run_id} --step-id {step_id} "
    "--agent {agent} --prompt {prompt} --repo {repo} --report {report}"
)

# Create runner
runner = StepRunner(
    execution_template=template,
    repo_dir=Path("/path/to/repo"),
    logs_dir=Path(".agents/logs"),
    template_context={
        "python": sys.executable,
        "wrapper": Path("src/agent_orchestrator/wrappers/claude_wrapper.py")
    },
    default_args=["--model", "sonnet", "--timeout", "3600"]
)

# Launch step
launch = runner.launch(
    step=step,
    run_id="abc123",
    report_path=Path(".agents/reports/abc123__plan.json"),
    prompt_path=Path("prompts/planning.md")
)
```

### Custom Model Configuration

Override the default model binary via environment variable:

```bash
export CLAUDE_CLI_BIN=/usr/local/bin/claude-beta
export CODEX_EXEC_BIN=/opt/codex/bin/codex

# Wrapper will use these binaries instead of defaults
python -m agent_orchestrator.wrappers.claude_wrapper ...
```

### Forwarding Additional Arguments

Pass model-specific arguments after the standard orchestrator args:

```bash
python -m agent_orchestrator.wrappers.claude_wrapper \
  --run-id abc123 \
  --step-id plan \
  --agent planner \
  --prompt prompt.md \
  --repo /repo \
  --report report.json \
  -- \
  --temperature 0.7 \
  --max-tokens 4000
