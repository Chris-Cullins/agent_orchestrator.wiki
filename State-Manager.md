### Authentication Handling

Authentication is injected into Git URLs for HTTPS operations:
- Original URL: `https://github.com/user/repo.wiki.git`
- Authenticated URL: `https://x-access-token:TOKEN@github.com/user/repo.wiki.git`
- Credentials are sanitized in error messages for security

### State Verification

Before any mutating operations, the manager verifies repository state:
- **Clean check**: Ensures no uncommitted changes before updates
- **Branch verification**: Confirms current branch matches target
- **Remote tracking**: Validates connection to origin

## Important Functions/Classes

### `GitRepositoryManager`

#### Constructor Options
```typescript
interface GitRepositoryManagerOptions {
  remoteUrl: string;      // Git HTTPS or SSH URL
  localPath: string;      // Absolute path for local clone
  token?: string;         // PAT for authentication
  branch?: string;        // Target branch (default: 'master')
  mode?: RepositoryMode;  // Lifecycle mode (default: 'incremental')
  shallow?: boolean;      // Use --depth 1 clone (default: false)
}
```

#### `prepare(): Promise<void>`
Initializes repository state based on configured mode. Must be called before any other operations. Idempotent—safe to call multiple times.

#### `status(): Promise<RepositoryStatus>`
Returns comprehensive repository state:
```typescript
interface RepositoryStatus {
  exists: boolean;              // Repository cloned locally
  clean: boolean;               // No uncommitted changes
  branch: string;               // Current branch name
  ahead: number;                // Commits ahead of remote
  behind: number;               // Commits behind remote
  uncommittedChanges: string[]; // List of modified files
}
```

#### `commit(message: string): Promise<boolean>`
Stages all changes and creates a commit. Returns `true` if changes were committed, `false` if repository was already clean.

#### `push(): Promise<void>`
Pushes local commits to the remote branch. Uses `HEAD:branch` syntax to handle detached HEAD states safely.

#### `update(): Promise<void>`
Synchronizes with remote state:
1. Verifies clean working directory
2. Fetches from origin
3. Checks out target branch
4. Hard resets to `origin/branch`

**⚠️ Warning**: Will throw if uncommitted changes exist.

#### `clean(): Promise<void>`
Recursively deletes the entire local repository directory. Irreversible—use with caution.

### `GitHubWikiWriter`

#### `writeDocumentation(pages: Map<string, string>): Promise<void>`
Primary method for persisting wiki pages:
1. Ensures repository is prepared
2. Writes all pages to `.md` files
3. Generates `_Sidebar.md` navigation
4. Commits and pushes if changes detected
5. Skips commit/push if content unchanged

#### `readPage(pageName: string): Promise<string | undefined>`
Reads existing wiki page content for incremental updates. Returns `undefined` if page doesn't exist.

#### Page Name Mapping
Converts human-readable page names to filesystem-safe filenames:
- `"Home"` → `Home.md`
- `"State Manager"` → `State-Manager.md`
- `"API / Gateway"` → `API--Gateway.md`

## Developer Notes

### Error Handling

1. **Uncommitted Changes**: `update()` fails fast if working directory isn't clean—prevents accidental data loss
2. **Authentication Failures**: Git commands redact URLs in error messages to avoid token leakage
3. **Network Issues**: No automatic retry logic—callers must implement retry strategies
4. **Missing Repository**: `status()` returns `exists: false` rather than throwing

### Best Practices

1. **Always call `prepare()` first**: Required before any Git operations
2. **Check status before mutating**: Use `status()` to verify clean state before `update()` or `commit()`
3. **Use `shallow: true` for large repos**: Significantly faster cloning for repos with deep history
4. **Prefer `incremental` mode**: Safest default for automated workflows
5. **Test with `reuse-or-clone`**: Faster iteration during development

### Gotchas

- **Branch naming**: GitHub wikis use `master` by default, not `main`
- **Sidebar ordering**: Home always appears first, Architecture second, rest alphabetically
- **Content normalization**: Line endings normalized to LF, trailing newlines enforced
- **Shallow clones**: Cannot push new commits from shallow clones—only works for read operations
- **Detached HEAD**: `push()` uses `HEAD:branch` to handle detached states
- **Token scope**: GitHub PAT needs `repo` scope for private wikis
- **Wiki URL format**: Must end with `.wiki.git` (e.g., `https://github.com/user/repo.wiki.git`)

### Configuration via Environment

```bash
# Repository mode
WIKI_REPO_MODE=incremental  # fresh | incremental | reuse-or-clone

# Repository location
WIKI_REPO_URL=https://github.com/user/repo.wiki.git
WIKI_REPO_PATH=.wiki

# Authentication
GITHUB_TOKEN=ghp_xxxxxxxxxxxx

# Optional settings
WIKI_REPO_BRANCH=master
WIKI_REPO_SHALLOW=true
WIKI_COMMIT_MESSAGE="Update wiki documentation"
```

## Usage Examples

### Basic Usage
```typescript
import { GitRepositoryManager } from './git-repository-manager.js';

const manager = new GitRepositoryManager({
  remoteUrl: 'https://github.com/user/repo.wiki.git',
  localPath: '.wiki',
  token: process.env.GITHUB_TOKEN,
  branch: 'master',
  mode: 'incremental',
});

await manager.prepare();
await manager.commit('Update documentation');
await manager.push();
```

### Writing Wiki Pages
```typescript
import { GitHubWikiWriter } from './github-wiki-writer.js';

const writer = new GitHubWikiWriter({
  wikiRepoUrl: 'https://github.com/user/repo.wiki.git',
  localPath: '.wiki',
  token: process.env.GITHUB_TOKEN,
  mode: 'incremental',
});

const pages = new Map([
  ['Home', '# Welcome\n\nProject documentation.'],
  ['Architecture', '# Architecture\n\nSystem design...'],
  ['State Manager', '# State Manager\n\nGit operations...'],
]);

await writer.writeDocumentation(pages);
// Pages written, committed, and pushed automatically
```

### Checking Repository State
```typescript
const status = await manager.status();

if (!status.exists) {
  console.log('Repository not cloned yet');
} else if (!status.clean) {
  console.log('Uncommitted changes:', status.uncommittedChanges);
} else if (status.behind > 0) {
  console.log(`Behind remote by ${status.behind} commits`);
  await manager.update();
}
```

### Fresh Start Workflow
```typescript
const manager = new GitRepositoryManager({
  remoteUrl: 'https://github.com/user/repo.wiki.git',
  localPath: '.wiki',
  token: process.env.GITHUB_TOKEN,
  mode: 'fresh', // Always start clean
});

await manager.prepare();  // Deletes existing, clones fresh
// Now guaranteed to be in sync with remote
