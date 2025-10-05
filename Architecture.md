# Architecture
## Summary
The project delivers a CLI-driven orchestrator that executes multi-step software delivery workflows, coordinating prompts, gated execution, and run-state persistence to automate SDLC agent runs (`src/agent_orchestrator/cli.py:85`, `src/agent_orchestrator/orchestrator.py:110`). It wraps external AI tooling and infrastructure concerns such as git worktrees, reporting, and email alerts so agent steps run in controlled, repeatable pipelines (`src/agent_orchestrator/git_worktree.py:35`, `src/agent_orchestrator/notifications/email.py:187`).

## Architectural Pattern
- **Style**: Modular orchestration pipeline with pluggable executors and stateful workflow control
- **Key Technologies**: Python 3 CLI, YAML workflow specs, subprocess orchestration, JSON run reports, SMTP email, Git worktrees (`src/agent_orchestrator/workflow.py:19`, `src/agent_orchestrator/runner.py:39`, `src/agent_orchestrator/reporting.py:39`)

## Key Directories
- `src/agent_orchestrator/`: Core orchestration runtime, state management, gating, and CLI entrypoints (`src/agent_orchestrator/orchestrator.py:22`)
- `src/agent_orchestrator/workflows/`: YAML workflow definitions that wire agents, prompts, and control flow (`src/agent_orchestrator/workflows/workflow.yaml:1`)
- `src/agent_orchestrator/prompts/`: Prompt templates injected into agent executions with runtime context variables
- `src/agent_orchestrator/wrappers/`: Adapter scripts that translate orchestrator contracts into Claude/Codex CLI invocations (`src/agent_orchestrator/wrappers/claude_wrapper.py:61`)
- `config/`: Repository-level operational settings such as email notification defaults (`config/email_notifications.yaml`)
- `docs/`: Reference material including state schemas and operational guidance

## Architectural Areas
- **Workflow Orchestration Core** — Builds the event loop that enforces dependencies, gating, retries, loop-back, and state persistence for each run (`src/agent_orchestrator/orchestrator.py:110`, `src/agent_orchestrator/models.py:52`).
- **Execution Pipeline** — Uses templated subprocess launchers and configurable wrappers to invoke external agent CLIs with standardized contracts (`src/agent_orchestrator/runner.py:39`, `src/agent_orchestrator/wrappers/claude_wrapper.py:153`).
- **Workflow Definition & Prompting** — Loads YAML workflows and prompt files to describe steps, agents, and instructions consumed at runtime (`src/agent_orchestrator/workflow.py:19`, `src/agent_orchestrator/prompts/01_planning.md`).
- **State, Reporting & Notifications** — Normalizes run reports, writes run_state artifacts, and emits operational alerts via configurable channels (`src/agent_orchestrator/reporting.py:39`, `src/agent_orchestrator/state.py:8`, `src/agent_orchestrator/notifications/email.py:171`).
- **Environment & Gate Automation** — Manages git worktrees, file-backed gates, and artifact propagation to control when steps may run and how outputs are surfaced (`src/agent_orchestrator/git_worktree.py:35`, `src/agent_orchestrator/gating.py:35`).

## Component Interactions
- CLI setup parses arguments, loads workflows, configures gates, and instantiates the orchestrator and runner (`src/agent_orchestrator/cli.py:85`).
- Orchestrator consults dependency status and gate evaluators before launching each step via the runner (`src/agent_orchestrator/orchestrator.py:140`).
- StepRunner renders execution templates into subprocess calls that invoke provider-specific wrappers with shared context (`src/agent_orchestrator/runner.py:71`).
- RunReportReader ingests agent output, updating RunState and triggering notifications or retries while persisting artifacts (`src/agent_orchestrator/orchestrator.py:199`, `src/agent_orchestrator/reporting.py:39`).

## Data Flow
- CLI command → argument parsing/build_runner → Orchestrator initialization (`src/agent_orchestrator/cli.py:171`).
- Orchestrator scheduler → StepRunner → wrapper subprocess → external agent execution (`src/agent_orchestrator/runner.py:118`).
- Agent stdout/run report → RunReportReader → RunState persistence and artifact directories (`src/agent_orchestrator/reporting.py:39`, `src/agent_orchestrator/state.py:12`).
- RunState updates → Gate evaluators & notification services → external systems (email, human operators) (`src/agent_orchestrator/gating.py:35`, `src/agent_orchestrator/notifications/email.py:187`).

## Diagram

## Diagram

```mermaid
graph TD
    CLI[CLI] --> WF[Workflow Loader]
    WF --> OR[Orchestrator]
    OR --> SR[StepRunner]
    SR --> WR[LLM Wrapper]
    WR --> RP[Run Report]
    RP --> OR
    OR --> ST[State Store]
    OR --> NS[Notification Service]
    OR --> GE[Gate Evaluators]
```
