# ... run orchestrator ...
    
    # Cleanup
    if not args.git_worktree_keep:
        persist_worktree_outputs(worktree_handle.path, repo_root, run_id)
        worktree_manager.remove(worktree_handle)
```

## Important Functions/Classes

### `GitWorktreeManager.__init__(repo_dir, git_executable="git")`
Initializes the manager by resolving the repository root. Validates that `repo_dir` is within a git repository.

**Raises:** `GitWorktreeError` if not a valid git repository

### `GitWorktreeManager.create(root=None, ref=None, branch=None)`
Creates a new worktree with security validations.

**Parameters:**
- `root`: Directory to place worktrees (default: `<repo>/.agents/worktrees`)
- `ref`: Git ref to base worktree on (default: `HEAD`)
- `branch`: Branch name (default: auto-generated `agents/run-<uuid>`)

**Returns:** `GitWorktreeHandle` with worktree metadata

**Path Resolution:**
- Absolute paths: Used directly after validation
- Relative paths: Resolved relative to `repo_root`
- `None`: Uses `<repo>/.agents/worktrees`

**Branch Name Sanitization:**
- Slashes (`/`) in branch names are replaced with `__` for directory names
- Example: `agents/run-abc123` → directory `agents__run-abc123`

### `GitWorktreeManager.remove(handle, force=True, delete_branch=True)`
Removes a worktree and optionally deletes its branch.

**Parameters:**
- `handle`: The `GitWorktreeHandle` from creation
- `force`: Use `--force` flag (removes even with uncommitted changes)
- `delete_branch`: Delete the associated branch after removal

**Branch Deletion:**
- Uses `-D` flag if `force=True`, otherwise `-d`
- Logs warning if branch deletion fails but does not raise exception

### `GitWorktreeManager._validate_branch_name(branch)`
Validates branch names to prevent command injection attacks.

**Security Checks:**
- Must match regex: `^[a-zA-Z0-9/_-]+$`
- Cannot contain `..` (directory traversal)
- Cannot start with `-` (option injection)

**Raises:** `GitWorktreeError` if validation fails

### `persist_worktree_outputs(worktree_path, repo_root, run_id)`
Copies worktree artifacts to the primary repository.

**Returns:** Destination path (whether or not source existed)

**Behavior:**
- Creates destination directories if they don't exist
- Merges directories if destination already exists (`dirs_exist_ok=True`)
- Returns early if source doesn't exist (no error)

## Developer Notes

### Security Considerations

**Branch Name Validation:** Always performed to prevent shell injection through malicious branch names. Do not skip or bypass this validation.

**Path Validation:** Worktree paths must be within `repo_root.parent` to prevent directory traversal attacks. This is enforced using `Path.relative_to()`.

**Atomic Operations:** Git handles existence checks atomically to avoid race conditions between worktree creation attempts.

### Error Handling Best Practices

**Git Command Failures:** All git operations wrap `subprocess.CalledProcessError` with `GitWorktreeError` and include stderr/stdout for debugging.

**Cleanup Resilience:** The CLI cleanup logic catches `shutil.Error` during artifact persistence to ensure worktree removal still occurs even if copying fails.

**Branch Deletion:** Non-fatal errors during branch deletion are logged as warnings rather than failures to ensure cleanup completes.

### Path Handling Gotchas

**Branch Name to Directory Mapping:** Branch names containing `/` are converted to `__` for filesystem compatibility. This is one-way (not reversed during removal).

**Expanduser/Resolve:** All paths are normalized with `.expanduser().resolve()` to handle `~` and relative paths consistently.

**Worktree Root Resolution:**
- `None` → `<repo>/.agents/worktrees/`
- Relative path → resolved relative to repo root
- Absolute path → validated and used directly

### Integration with Orchestrator

**Run ID Override:** When using git worktrees, the worktree's run ID becomes the orchestrator's run ID for consistency.

**Working Directory:** The orchestrator uses `worktree_handle.path` as the repository directory, isolating all file operations to the worktree.

**Artifact Structure:** The orchestrator creates run-specific directories under `.agents/runs/<run_id>/` which are copied back to the primary repo during cleanup.

### Testing Considerations

**Temporary Repositories:** Tests create real git repositories with `git init` to test actual git operations.

**Cleanup Verification:** Tests verify both worktree directory removal and branch deletion after cleanup.

**Error Simulation:** Mock `persist_worktree_outputs` to raise `shutil.Error` and verify cleanup still occurs.

## Usage Examples

### Basic Worktree Creation and Cleanup

```python
from pathlib import Path
from agent_orchestrator.git_worktree import GitWorktreeManager

# Initialize manager
manager = GitWorktreeManager(Path("/path/to/repo"))

# Create worktree
handle = manager.create()
print(f"Worktree created at: {handle.path}")
print(f"Branch: {handle.branch}")
print(f"Run ID: {handle.run_id}")

# ... perform work in the worktree ...

# Clean up
manager.remove(handle)
```

### Custom Worktree Configuration

```python
# Create worktree from specific ref with custom branch name
handle = manager.create(
    root=Path("/tmp/worktrees"),
    ref="develop",
    branch="feature/my-test-run"
)
```

### Persist Artifacts Before Cleanup

```python
from agent_orchestrator.git_worktree import persist_worktree_outputs

# Create and use worktree
handle = manager.create()
# ... orchestrator creates artifacts in handle.path/.agents/runs/<run_id>/ ...

# Copy artifacts back to main repo
destination = persist_worktree_outputs(
    worktree_path=handle.path,
    repo_root=manager.repo_root,
    run_id=handle.run_id
)
print(f"Artifacts copied to: {destination}")

# Clean up worktree
manager.remove(handle)
```

### CLI Usage

```bash
# Basic worktree automation
agent-orchestrator run \
  --repo /path/to/repo \
  --workflow workflow.yaml \
  --git-worktree

# Custom worktree configuration
agent-orchestrator run \
  --repo /path/to/repo \
  --workflow workflow.yaml \
  --git-worktree \
  --git-worktree-ref main \
  --git-worktree-branch agents/custom-run \
  --git-worktree-root /tmp/custom-worktrees

# Keep worktree for debugging
agent-orchestrator run \
  --repo /path/to/repo \
  --workflow workflow.yaml \
  --git-worktree \
  --git-worktree-keep
```

### Error Handling Pattern

```python
from agent_orchestrator.git_worktree import GitWorktreeError

try:
    manager = GitWorktreeManager(Path("/invalid/path"))
except GitWorktreeError as e:
    print(f"Not a git repository: {e}")

try:
    handle = manager.create(branch="../../etc/passwd")
except GitWorktreeError as e:
    print(f"Invalid branch name: {e}")
