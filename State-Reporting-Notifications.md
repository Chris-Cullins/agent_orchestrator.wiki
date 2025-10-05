# State, Reporting & Notifications

## Overview
- Coordinates on-disk workflow state, run-report ingestion, and operator-facing notifications so orchestrated runs can resume, debug, and alert reliably.
- Persists run progress snapshots to support restarts, auditing, and loop-back management.
- Normalizes and validates agent-produced run reports before they feed downstream status decisions.
- Surfaces failure and human-input events through configurable SMTP email alerts.

### Key Components
- `src/agent_orchestrator/state.py`: `RunStatePersister` handles JSON persistence for `RunState`.
- `docs/state_file_schema.md`: canonical schema reference for `run_state.json`.
- `src/agent_orchestrator/reporting.py`: `RunReportReader` loads run reports with retry and schema validation.
- `src/agent_orchestrator/run_report_format.py`: utilities for instructing agents and rejecting placeholder content.
- `config/email_notifications.yaml`: default email notification settings.
- `src/agent_orchestrator/notifications/email.py`: email notification configs, transport helpers, and the SMTP-backed service.
- `src/agent_orchestrator/models.py`: shared dataclasses for steps, run state, and run reports.

### How It Works
- **State persistence**: The orchestrator mutates `RunState` as steps start, finish, or loop. `RunStatePersister.save()` serializes `RunState.to_dict()` to `run_state.json` with UTF-8 encoding and directories auto-created so reruns can resume.
- **Run report ingestion**: After each step, `RunReportReader.read()` retries partial writes, enforces a minimal schema (optionally via JSON Schema), and returns a `RunReport`. Placeholder text is scrubbed downstream with `normalize_run_report_payload()` before state updates or notifications.
- **Notification pipeline**: `build_email_notification_service()` loads YAML config (repo-specific overrides supported). `EmailNotificationService.start()` activates the service per run; execution failures trigger `notify_failure()`, human-in-the-loop pauses trigger `notify_human_input()`. Messages are assembled with contextual metadata and dispatched through `_SMTPConnection`, respecting TLS/login settings.
- **Operational flow**: When a step fails, its report is read, state is updated, and `StepNotification` is passed to the email service. For human input, the service sends instructions pointing at `manual_input_path`, while orchestrator loops until the file is populated.

### Important Functions & Classes
- `RunStatePersister(path: Path)` (`src/agent_orchestrator/state.py`): ensures parent dirs exist, exposes `.save(state)` and `.load()` (returns `dict | None`) plus `.path` accessors and `.set_path()` for dynamic relocation.
- `RunState.to_dict()` (`src/agent_orchestrator/models.py`): converts paths to strings, injects fresh `updated_at`, and delegates to `StepRuntime.to_dict()` for per-step fields like `attempts`, `iteration_count`, `manual_input_path`, and notification flags.
- `RunReportReader(schema_path=None, retry_attempts=3, retry_delay=0.2)` (`src/agent_orchestrator/reporting.py`):
  - Retries transient JSON decode failures (useful when writer and reader overlap).
  - Validates structure: required fields (`schema`, `run_id`, etc.), optional artifacts/metrics/logs arrays, uppercase status normalization.
  - Raises `RunReportError` with descriptive context on missing files, invalid JSON, or schema failures.
- `build_run_report_instructions()` (`src/agent_orchestrator/run_report_format.py`): produces wrapper prompt guidance embedding the sentinel markers `<<<RUN_REPORT_JSON` and `RUN_REPORT_JSON>>>` plus explicit reminders to replace placeholders.
- `normalize_run_report_payload()` (`src/agent_orchestrator/run_report_format.py`): coerces list-ish fields, strips whitespace, and raises `PlaceholderContentError` if artifacts/logs/ended_at contain instructional text or are empty.
- `EmailNotificationConfig` & `SMTPSettings` (`src/agent_orchestrator/notifications/email.py`): structured configs with validation (`require_transport()` ensures enabled configs have sender, recipients, and SMTP).
- `EmailNotificationService` (`src/agent_orchestrator/notifications/email.py`):
  - `start(context)` toggles active mode and logs configuration.
  - `notify_failure(notification)` composes a summary with recent logs/error and report path.
  - `notify_human_input(notification)` directs operators to the manual input file and includes recent logs.
  - Uses dependency-injected `transport_factory` to aid testing (see `tests/test_email_notifications.py`).

### Developer Notes
- State writes are simple overwrites; ensure calls to `.save()` happen after every significant state change to avoid losing progress on crashes.
- `RunReportReader` retry loop relies on sleep—tune `retry_attempts`/`retry_delay` if agents emit very large reports.
- Optional `jsonschema` validation only runs when installed; absence downgrades to required-field checks. Keep schema version compatibility in sync with agent wrappers.
- Placeholder detection is case-insensitive and looks for phrases embedded anywhere in artifacts/logs; template updates should add phrases to `_PLACEHOLDER_*` tuples.
- Email configuration errors throw `EmailConfigError`; catch early in startup to prevent silent notification failures.
- Avoid storing secrets in `config/email_notifications.yaml`; prefer environment injection or runtime overrides.
- When human-in-the-loop steps run with `pause_for_human_input=True`, orchestrator expects manual input files to appear; notification handlers can automate creation (see `tests/test_notification_integration.py`).
- Tests provide real-world usage patterns—extend them when modifying retry semantics or notification payloads.

### Usage Examples
- **Persisting and reloading run state**
  ```python
  from pathlib import Path
  from agent_orchestrator.models import RunState, StepRuntime
  from agent_orchestrator.state import RunStatePersister

  state = RunState(
      run_id="run123",
      workflow_name="workflow",
      repo_dir=Path("/repo"),
      reports_dir=Path("/repo/.agents/runs/run123/reports"),
      manual_inputs_dir=Path("/repo/.agents/runs/run123/manual_inputs"),
      steps={"plan": StepRuntime()},
  )
  persister = RunStatePersister(Path("/repo/.agents/runs/run123/run_state.json"))
  persister.save(state)

  snapshot = persister.load()
  print(snapshot["steps"]["plan"]["status"])  # -> "PENDING"
  ```
- **Reading a run report with retry**
  ```python
  from pathlib import Path
  from agent_orchestrator.reporting import RunReportReader

  reader = RunReportReader(retry_attempts=5, retry_delay=0.05)
  report = reader.read(Path("/repo/.agents/runs/run123/reports/run123__plan.json"))
  print(report.status)  # e.g., "COMPLETED"
  ```
- **Normalizing agent payloads before persistence**
  ```python
  from agent_orchestrator.run_report_format import normalize_run_report_payload

  payload = {
      "artifacts": [" backlog/notes.md "],
      "logs": ["Documented planning decisions"],
      "ended_at": "2025-02-02T12:00:00.000000Z",
  }
  sanitized = normalize_run_report_payload(payload)
  ```
- **Sending notifications with injected transport (testing pattern)**
  ```python
  from agent_orchestrator.models import StepStatus
  from agent_orchestrator.notifications import RunContext, StepNotification
  from agent_orchestrator.notifications.email import EmailNotificationConfig, EmailNotificationService, SMTPSettings

  config = EmailNotificationConfig(
      enabled=True,
      sender="orchestrator@example.com",
      recipients=["dev@example.com"],
      smtp=SMTPSettings(host="smtp.example.com", port=25, use_tls=False),
  )
  outbox = []
  service = EmailNotificationService(config, transport_factory=lambda settings: DummyTransport(outbox))
  service.start(RunContext(run_id="run123", workflow_name="workflow", repo_dir=Path("/repo")))
  service.notify_failure(
      StepNotification(
          run_id="run123",
          workflow_name="workflow",
          step_id="plan",
          attempt=1,
          status=StepStatus.FAILED,
          trigger="failure",
          manual_input_path=None,
          report_path=Path("/repo/.agents/runs/run123/reports/run123__plan.json"),
          logs=["Syntax error in plan"],
          last_error="SyntaxError",
      )
  )
  ```

This page should equip developers to maintain persistence, reporting, and notification logic confidently, from schema updates to alert delivery.
