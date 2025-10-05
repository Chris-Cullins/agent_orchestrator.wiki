┌─────────────────┐
│   CLI Entry     │  User invokes workflows via command line
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   Orchestrator  │  Loads workflow YAML, initializes run state
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Workflow Engine│  Iterates through tasks, checks gating conditions
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Task Runner    │  Executes individual tasks with retry logic
└────────┬────────┘
         │
         ├────────────────────────┐
         ▼                        ▼
┌─────────────────┐      ┌─────────────────┐
│  Agent Wrapper  │      │  Git Worktree   │  Isolated workspace
└────────┬────────┘      └─────────────────┘
         │
         ▼
┌─────────────────┐
│  AI Model (API) │  Claude, Codex, or other LLMs
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Artifact Store │  Saves outputs, reports, logs
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  State Manager  │  Updates run_state.json
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Notifications  │  Sends email alerts on completion/failure
└─────────────────┘
