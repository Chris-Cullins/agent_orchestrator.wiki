### `parse_env(env_pairs: list[str] | None) -> dict[str, str]`

Parses `KEY=VALUE` pairs from `--env` arguments into a dictionary.

**Validation:**
- Raises `argparse.ArgumentTypeError` if any pair lacks `=` separator
- Supports values containing `=` (splits on first occurrence only)

### `_build_notification_service(repo_dir: Path) -> NotificationService`

Initializes the email notification service for workflow events.

**Behavior:**
- Looks for email configuration in repository
- Raises `SystemExit` with descriptive message on configuration errors
- Returns configured service for failure and human-input notifications

## Developer Notes

### Git Worktree Mode

When `--git-worktree` is enabled:

- **Isolation**: Each run operates in a separate git worktree with dedicated branch
- **Directory Structure**: Worktrees created under `<repo>/.agents/worktrees/` by default
- **Run ID Override**: Worktree handle provides run ID to ensure consistency
- **Artifact Persistence**: On cleanup, `.agents/` directory copied to main repo under `.agents/runs/<run_id>/`
- **Cleanup**: Worktree automatically removed unless `--git-worktree-keep` specified

**Important:** `--workdir` and `--git-worktree` are mutually exclusive.

### Resume Functionality

The `--start-at-step` option enables resuming failed workflows:

1. **State Discovery**: Searches for most recent `run_state.json` in `.agents/runs/*/`
2. **State Loading**: Reconstructs `RunState` with all step statuses
3. **Reset Logic**: Resets target step and all downstream dependencies to `PENDING`
4. **Run ID Preservation**: Maintains original run ID for continuity
5. **Directory Reuse**: Uses existing run directory structure

**Validation:**
- Exits with error if no existing state found
- Validates target step exists in workflow definition

### Environment Variable Injection

The system automatically injects several environment variables:

**Standard Variables:**
- `RUN_ID`: Unique run identifier
- `STEP_ID`: Current step identifier
- `AGENT_ID`: Agent type name
- `REPO_DIR`: Repository directory path
- `PROMPT_PATH`: Prompt file path
- `REPORT_PATH`: Output report path
- `MANUAL_RESULT_PATH`: Human input file path (if applicable)
- `STEP_ATTEMPT`: Current attempt number
- `ARTIFACTS_DIR`: Directory for step artifacts

**GitHub Issue Integration:**
When `--issue-number` is provided:
- `ISSUE_NUMBER`: GitHub issue number
- `ISSUE_MARKDOWN_PATH`: Path to fetched issue markdown (if artifact exists)
- `ISSUE_MARKDOWN_DIR`: Directory containing issue markdown
- `ISSUE_MARKDOWN_FILENAME`: Issue markdown filename

**Dependency Artifacts:**
For each dependency step with artifacts:
- `DEP_<STEP_ID>_ARTIFACT_<INDEX>`: Individual artifact path
- `DEP_<STEP_ID>_ARTIFACTS`: Comma-separated list of all artifacts

### Command Template Flexibility

Two execution modes are supported:

**Wrapper Mode** (recommended):
```bash
agent-orchestrator run --repo /path/to/repo --workflow workflow.yaml --wrapper /path/to/wrapper.sh
```

**Template Mode** (advanced):
```bash
agent-orchestrator run --repo /path/to/repo --workflow workflow.yaml \
  --command-template "python /custom/runner.py --run {run_id} --step {step_id}"
```

Template mode provides full control over command construction, useful for custom execution environments.

### Error Handling Strategy

The CLI uses exception-based error handling with user-friendly messages:

- **Configuration Errors**: Raised as `SystemExit` with descriptive message
- **Validation Errors**: Caught and converted to `argparse.ArgumentTypeError`
- **Runtime Errors**: Logged with context before raising `SystemExit`
- **Cleanup Errors**: Logged as warnings but don't prevent cleanup continuation

## Usage Examples

### Basic Workflow Execution

```bash
agent-orchestrator run \
  --repo /home/user/my-project \
  --workflow workflows/ci-workflow.yaml \
  --wrapper /opt/agent-wrapper.sh \
  --log-level DEBUG
```

### Workflow with Custom Environment

```bash
agent-orchestrator run \
  --repo /home/user/my-project \
  --workflow workflows/deploy.yaml \
  --wrapper scripts/agent-exec.sh \
  --env API_KEY=secret123 ENVIRONMENT=staging \
  --env DEPLOY_TARGET=us-west-2
```

### Git Worktree Isolation

```bash
agent-orchestrator run \
  --repo /home/user/my-project \
  --workflow workflows/refactor.yaml \
  --wrapper scripts/wrapper.sh \
  --git-worktree \
  --git-worktree-ref origin/main \
  --git-worktree-branch agents/refactor-auth
```

### Resume from Failed Step

```bash
# Initial run fails at step 'deploy'
agent-orchestrator run --repo /repo --workflow workflow.yaml --wrapper wrapper.sh

# Resume from 'deploy' step
agent-orchestrator run \
  --repo /repo \
  --workflow workflow.yaml \
  --wrapper wrapper.sh \
  --start-at-step deploy
```

### GitHub Issue Integration

```bash
agent-orchestrator run \
  --repo /home/user/my-project \
  --workflow workflows/issue-handler.yaml \
  --wrapper scripts/wrapper.sh \
  --issue-number 42 \
  --env GH_TOKEN=$GITHUB_TOKEN
```

### Custom Execution Template

```bash
agent-orchestrator run \
  --repo /home/user/my-project \
  --workflow workflows/custom.yaml \
  --command-template "docker run --rm -v {repo}:/workspace agent-runner --prompt {prompt} --output {report}" \
  --workdir /home/user/my-project/workspace
```

### Human-in-the-Loop Workflow

```bash
agent-orchestrator run \
  --repo /home/user/my-project \
  --workflow workflows/review-required.yaml \
  --wrapper scripts/wrapper.sh \
  --pause-for-human-input \
  --logs-dir /var/log/agents
```

### Advanced Configuration

```bash
agent-orchestrator run \
  --repo /home/user/my-project \
  --workflow workflows/complex.yaml \
  --wrapper scripts/wrapper.sh \
  --wrapper-arg --timeout=3600 \
  --wrapper-arg --memory-limit=4G \
  --schema schemas/report-v2.json \
  --gate-state-file .agents/gates.json \
  --max-attempts 3 \
  --max-iterations 5 \
  --poll-interval 2.0 \
  --git-worktree \
  --git-worktree-keep
