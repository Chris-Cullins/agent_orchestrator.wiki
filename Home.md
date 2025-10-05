# Agent Orchestrator

A sophisticated Python-based automation framework for orchestrating AI-powered development workflows, from planning and implementation to testing, code review, and deployment.

## Overview

Agent Orchestrator is an intelligent workflow automation system designed to manage end-to-end software development lifecycle (SDLC) tasks. It coordinates multiple specialized AI agents to autonomously handle GitHub issues, generate code, run tests, perform code reviews, manage pull requests, and maintain technical documentation—all through configurable YAML-based workflows.

## Key Features

### Workflow Orchestration
- **Multi-Agent Coordination**: Orchestrates specialized agents for planning, coding, testing, reviewing, and deployment
- **Flexible Workflows**: YAML-based workflow definitions supporting sequential and conditional task execution
- **State Management**: Persistent state tracking with artifact generation and detailed execution logs
- **Git Worktree Integration**: Isolated development environments for parallel workflow execution

### Development Automation
- **Issue-Driven Development**: Automatically fetches GitHub issues, generates implementation plans, and creates pull requests
- **Intelligent Code Review**: Automated code quality analysis and review comment generation
- **Test Management**: Coverage analysis, test generation, flaky test detection, and test quarantine management
- **PR Lifecycle**: Automated PR creation, review handling, fixing issues, and merging

### Quality & Maintenance
- **Coverage Analysis**: Identifies coverage gaps and generates targeted tests to improve code coverage
- **Tech Debt Mining**: Analyzes codebase for technical debt and generates actionable backlog items
- **Flaky Test Detection**: CI history analysis to identify and remediate unreliable tests
- **Documentation Updates**: Automatic documentation generation and synchronization

### Observability
- **Comprehensive Reporting**: JSON and Markdown reports for every workflow execution
- **Email Notifications**: Configurable SMTP-based notifications for workflow events
- **Execution Logs**: Detailed logs for debugging and audit trails
- **Artifact Management**: Structured storage of plans, reviews, and PR metadata

## Architecture

The system is built around a modular architecture with the following core components:

- **Runner**: Executes individual workflow tasks with retry logic and state persistence
- **Orchestrator**: Coordinates multi-task workflows with dependency management
- **Workflow Engine**: Parses YAML workflow definitions and manages execution flow
- **State Manager**: Handles persistent state and artifact storage across workflow runs
- **Git Worktree Manager**: Creates and manages isolated Git worktrees for parallel execution
- **Notification System**: Delivers workflow status updates via email
- **AI Wrappers**: Interfaces with Claude and other AI models for agent execution

### Workflow Types

| Workflow | Purpose |
|----------|---------|
| `workflow.yaml` | Standard development workflow (issue → code → test → review → merge) |
| `workflow_github_issue.yaml` | GitHub issue-driven development automation |
| `workflow_issue_driven.yaml` | Alternative issue processing workflow |
| `workflow_pr_review_fix.yaml` | PR review and fix iteration loop |
| `workflow_code_review_loop.yaml` | Continuous code quality monitoring |
| `workflow_coverage_gap_filler.yaml` | Test coverage improvement automation |
| `workflow_flaky_test_doctor.yaml` | Flaky test detection and remediation |
| `workflow_backlog_miner.yaml` | Technical debt and backlog generation |
| `workflow_todo_issue_sync.yaml` | TODO comment to GitHub issue synchronization |
| `lightweight_workflow.yaml` | Simplified workflow for quick tasks |

## Quick Links

- **[Project Setup & Installation](Setup.md)** - Get started with Agent Orchestrator
- **[Workflow Configuration](Workflows.md)** - Learn how to define and customize workflows
- **[Agent Prompts Reference](Agents.md)** - Documentation for all available agents
- **[State & Artifacts](State-Management.md)** - Understanding state files and artifacts
- **[Notification Configuration](Notifications.md)** - Configure email alerts
- **[Development Guide](Development.md)** - Contributing and extending the framework
- **[API Reference](API-Reference.md)** - Detailed API documentation
- **[Troubleshooting](Troubleshooting.md)** - Common issues and solutions

## Use Cases

- **Autonomous Issue Resolution**: Automatically process GitHub issues from planning to PR merge
- **Continuous Quality Improvement**: Maintain code coverage, reduce tech debt, fix flaky tests
- **PR Review Automation**: Review incoming PRs and provide actionable feedback
- **Documentation Maintenance**: Keep documentation in sync with code changes
- **Backlog Management**: Mine codebase for improvements and maintain organized backlogs

## Project Status

Agent Orchestrator is under active development with a comprehensive test suite and CI/CD pipeline. See [CHANGELOG.md](CHANGELOG.md) for recent updates and [backlog/TODO.md](backlog/TODO.md) for planned features.
