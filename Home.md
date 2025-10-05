# Agent Orchestrator

A Python-based autonomous workflow orchestration system for managing complex software development lifecycle (SDLC) tasks using AI agents.

## Overview

Agent Orchestrator is a framework designed to automate and orchestrate multi-stage software development workflows. It coordinates specialized AI agents to handle tasks such as code implementation, testing, documentation, code reviews, PR management, and CI/CD operations. The system maintains state across workflow executions, provides comprehensive reporting, and supports notifications for workflow events.

## Key Features

- **Multi-Stage Workflow Orchestration**: Execute complex workflows with dependencies, retry logic, and state management
- **Specialized AI Agents**: Pre-configured agents for specific SDLC tasks including:
  - GitHub issue fetching and planning
  - Code implementation and review
  - Documentation generation and updates
  - Pull request management (creation, review, fixing, merging)
  - Test generation, analysis, and quarantine management
  - Code coverage analysis and validation
  - Technical debt mining and backlog consolidation
  - CI/CD history analysis and flake detection
- **Git Worktree Integration**: Isolated development environments for parallel workflow execution
- **Comprehensive Reporting**: JSON-based reports with execution metrics, artifacts, and outcomes
- **Email Notifications**: Configurable email alerts for workflow completion and failures
- **Flexible Configuration**: YAML-based workflow definitions with support for custom prompts and parameters

## Architecture

The system is built around several core components:

- **Runner**: Executes individual workflow stages with retry logic and error handling
- **Orchestrator**: Coordinates multi-stage workflows with dependency resolution
- **Workflow Engine**: Loads and validates workflow definitions from YAML files
- **State Management**: Tracks execution state, artifacts, and metadata across runs
- **Reporting System**: Generates structured reports in multiple formats (JSON, Markdown)
- **Notification System**: Delivers workflow status updates via email
- **Git Worktree Manager**: Manages isolated Git worktrees for concurrent workflow execution

## Documentation

- [AGENTS.md](AGENTS.md) - Detailed documentation of available agents and their capabilities
- [CHANGELOG.md](CHANGELOG.md) - Version history and release notes
- [README.md](README.md) - Getting started guide and installation instructions
- [sdlc_agents_orchestrator_guide.md](sdlc_agents_orchestrator_guide.md) - Comprehensive usage guide
- [docs/state_file_schema.md](docs/state_file_schema.md) - State file format specification

## Workflows

The system includes several pre-built workflows located in `src/agent_orchestrator/workflows/`:

- **workflow.yaml** - Standard development workflow
- **workflow_github_issue.yaml** - GitHub issue-driven development
- **workflow_issue_driven.yaml** - Issue planning and implementation
- **workflow_code_review_loop.yaml** - Automated code review process
- **workflow_pr_review_fix.yaml** - PR review and fix automation
- **workflow_coverage_gap_filler.yaml** - Test coverage improvement
- **workflow_flaky_test_doctor.yaml** - Flaky test detection and remediation
- **workflow_backlog_miner.yaml** - Technical debt and backlog analysis
- **workflow_todo_issue_sync.yaml** - TODO comment synchronization with issues

## Quick Start

Install the package:

```bash
pip install -e .
```

Run a workflow:

```bash
agent-orchestrator run workflow.yaml
```

View execution logs and artifacts in `.agents/runs/{run_id}/`.

## Project Structure

- `src/agent_orchestrator/` - Core orchestration engine
- `src/agent_orchestrator/prompts/` - Agent prompt templates
- `src/agent_orchestrator/workflows/` - Workflow definitions
- `src/agent_orchestrator/notifications/` - Notification providers
- `tests/` - Test suite
- `.agents/runs/` - Workflow execution logs, artifacts, and reports
- `config/` - Configuration files (e.g., email notifications)
- `backlog/` - Project backlog and technical debt tracking
