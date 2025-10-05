### Email Implementation (`src/agent_orchestrator/notifications/email.py`)

#### `EmailNotificationService`
SMTP-based notification implementation with the following features:
- Configurable sender, recipients, and SMTP settings
- Subject prefix customization
- Formatted email bodies with workflow context, logs, and error details
- Safe error handling (failures to send don't crash the orchestrator)
- Dependency injection for testing via `transport_factory`

#### `EmailNotificationConfig`
Configuration dataclass with validation:
```python
@dataclass
class EmailNotificationConfig:
    enabled: bool = False
    sender: str | None = None
    recipients: list[str] = field(default_factory=list)
    smtp: SMTPSettings | None = None
    subject_prefix: str = "[Agent Orchestrator]"
```

The `require_transport()` method validates that all required fields are present when notifications are enabled, raising `EmailConfigError` for missing configuration.

#### `SMTPSettings`
SMTP connection parameters:
- `host`: SMTP server hostname
- `port`: SMTP server port (typically 587 for TLS, 25 for unencrypted)
- `username`/`password`: Optional authentication credentials
- `use_tls`: Whether to use STARTTLS (default: `true`)
- `timeout`: Connection timeout in seconds (default: 30.0)

#### Configuration Loading
`load_email_notification_config(repo_dir, *, config_path=None)` loads settings from YAML:
- Default location: `config/email_notifications.yaml` relative to repo root
- Returns disabled configuration if file doesn't exist (fail-safe default)
- Validates all fields and raises `EmailConfigError` for invalid configuration
- Calls `require_transport()` to ensure enabled configurations are complete

## How It Works

### Initialization Flow

1. **Orchestrator Construction**: The `Orchestrator` accepts an optional `notification_service` parameter (defaults to `NullNotificationService`)
2. **Service Startup**: When `orchestrator.run()` begins, it calls `notification_service.start(context)` with run metadata
3. **Event Monitoring**: During workflow execution, the orchestrator monitors step state transitions

### Event Dispatch

#### Failure Notifications
Triggered when a step transitions to `FAILED` status:
```python
def _notify_failure(self, step_id: str, runtime: StepRuntime) -> None:
    if runtime.notified_failure or runtime.status != StepStatus.FAILED:
        return
    notification = self._build_step_notification(step_id, runtime, trigger="failure")
    self._notifications.notify_failure(notification)
    runtime.notified_failure = True
```

The `notified_failure` flag prevents duplicate notifications for the same failure event.

#### Human Input Notifications
Triggered when a step transitions to `WAITING_ON_HUMAN` status:
```python
def _notify_human_input(self, step_id: str, runtime: StepRuntime) -> None:
    if runtime.notified_human_input or runtime.status != StepStatus.WAITING_ON_HUMAN:
        return
    notification = self._build_step_notification(step_id, runtime, trigger="human_input")
    self._notifications.notify_human_input(notification)
    runtime.notified_human_input = True
```

The `notified_human_input` flag prevents duplicate notifications while waiting for input.

### Email Notification Flow

1. **Configuration Check**: `_should_send()` verifies the service is active, enabled, and has recipients
2. **Message Construction**: Build subject and body based on notification type
3. **SMTP Connection**: Create context-managed connection using `_SMTPConnection`
4. **Send**: Use Python's `EmailMessage` to format and transmit the email
5. **Error Handling**: Log exceptions but don't propagate (graceful degradation)

#### Email Body Templates

**Failure notifications** include:
- Workflow name, run ID, step ID, attempt number
- Status and error summary
- Recent logs (up to 10 lines)
- Path to run report

**Human input notifications** include:
- Workflow name, run ID, step ID, attempt number
- Path to manual input file
- Recent logs (up to 10 lines)
- Path to latest run report

### Shutdown Flow

When the orchestrator completes or crashes, `_stop_notifications()` is called in a `finally` block to clean up resources.

## Important Functions/Classes

### `build_email_notification_service(repo_dir, *, logger=None, config_path=None)`
Convenience factory function that:
1. Loads email configuration from disk
2. Constructs and returns an `EmailNotificationService` instance

**Usage**:
```python
service = build_email_notification_service(repo_dir)
orchestrator = Orchestrator(..., notification_service=service)
```

### `_SMTPConnection` (Context Manager)
Internal helper that manages SMTP connection lifecycle:
- Opens connection on `__enter__`
- Enables TLS if configured
- Authenticates if credentials provided
- Ensures cleanup via `quit()` or `close()` on `__exit__`

**Why this exists**: Provides reliable resource cleanup even if email sending fails, preventing connection leaks.

### `_build_step_notification(step_id, runtime, trigger)`
Internal orchestrator method that constructs a `StepNotification` from runtime state:
```python
return StepNotification(
    run_id=self._state.run_id,
    workflow_name=self._workflow.name,
    step_id=step_id,
    attempt=runtime.attempts,
    status=runtime.status,
    trigger=trigger,
    manual_input_path=runtime.manual_input_path,
    report_path=runtime.report_path,
    logs=list(runtime.logs),
    last_error=runtime.last_error,
)
```

### Configuration Validation Functions

#### `_parse_smtp_settings(data: dict) -> SMTPSettings`
Validates and parses SMTP configuration block:
- Requires `host` (non-empty string) and `port` (integer)
- Validates types for all optional fields
- Strips whitespace from strings
- Returns `None` for empty username/password values

#### `EmailNotificationConfig.require_transport()`
Validates that enabled configurations have all required fields:
```python
def require_transport(self) -> None:
    if not self.enabled:
        return
    if not self.sender:
        raise EmailConfigError("Email notifications enabled but 'sender' is missing")
    if not self.recipients:
        raise EmailConfigError("Email notifications enabled but 'recipients' list is empty")
    if not self.smtp:
        raise EmailConfigError("Email notifications enabled but SMTP settings are missing")
```

## Developer Notes

### Idempotency Guarantees

The notification system uses state flags (`notified_failure`, `notified_human_input`) to ensure each event is dispatched exactly once, even if the orchestrator polls the same state multiple times.

**Important**: These flags are persisted in `RunState` and survive orchestrator restarts. If you resume a workflow from a saved state, already-notified events won't trigger duplicate notifications.

### Error Handling Philosophy

All notification operations are wrapped in defensive exception handling that logs errors but doesn't propagate them. This ensures that notification failures never crash the orchestrator or prevent workflow execution.

```python
try:
    self._notifications.notify_failure(notification)
    runtime.notified_failure = True
except Exception:  # pragma: no cover - defensive logging
    self._log.exception("failed to dispatch failure notification step=%s", step_id)
```

### Testing Considerations

#### Dependency Injection
The `EmailNotificationService` accepts a `transport_factory` parameter for testing:

```python
class DummyTransport:
    def __init__(self, store: list):
        self.store = store
    
    def __enter__(self):
        return self
    
    def send_message(self, message):
        self.store.append(message)
    
    def __exit__(self, exc_type, exc, tb):
        pass

sent_messages = []
service = EmailNotificationService(
    config,
    transport_factory=lambda settings: DummyTransport(sent_messages)
)
```

This eliminates actual SMTP connections during tests while still exercising all message construction logic.

#### Integration Testing
See `tests/test_notification_integration.py` for examples of testing the full orchestrator-to-notification flow using mocked services.

### Configuration Best Practices

1. **Never commit credentials**: Use environment variable substitution or external secret management
2. **Test configuration on startup**: Call `load_email_notification_config()` early to catch errors before workflow execution
3. **Use subject prefixes**: Help recipients filter/route notifications (e.g., `[Production]`, `[Staging]`)
4. **Limit recipient lists**: Avoid notification fatigue by targeting only relevant stakeholders

### Common Pitfalls

#### Missing Configuration File
If `config/email_notifications.yaml` doesn't exist, notifications silently disable. This is intentional (fail-safe default), but can be confusing during initial setup. Always verify the config file exists and `enabled: true` is set.

#### SMTP Authentication Failures
If authentication fails, the service logs an exception but continues. Check logs for `"Failed to send notification email"` to diagnose SMTP issues.

#### Port Selection
- Port 587: STARTTLS (use with `use_tls: true`)
- Port 465: Implicit SSL (not supported by this implementation)
- Port 25: Unencrypted (use with `use_tls: false`, not recommended)

#### Notification Timing
Failure notifications are sent **after** all retry attempts are exhausted, not on the first failure. If `max_attempts: 3`, the notification dispatches only when the step has failed 3 times.

## Usage Examples

### Basic Setup

**1. Create configuration file** (`config/email_notifications.yaml`):
```yaml
enabled: true
sender: "orchestrator@company.com"
recipients:
  - "dev-team@company.com"
  - "oncall@company.com"
smtp:
  host: "smtp.company.com"
  port: 587
  username: "orchestrator"
  password: "${SMTP_PASSWORD}"  # Use env var substitution
  use_tls: true
  timeout: 30
subject_prefix: "[Agent Orchestrator]"
```

**2. Build notification service**:
```python
from agent_orchestrator.notifications.email import build_email_notification_service

notification_service = build_email_notification_service(
    repo_dir=Path("/path/to/repo"),
    logger=logging.getLogger(__name__)
)
```

**3. Pass to orchestrator**:
```python
orchestrator = Orchestrator(
    workflow=workflow,
    workflow_root=workflow_root,
    repo_dir=repo_dir,
    report_reader=report_reader,
    state_persister=state_persister,
    runner=runner,
    notification_service=notification_service
)

orchestrator.run()
```

### Custom Notification Implementation

To implement a new notification channel (e.g., Slack, PagerDuty):

```python
from agent_orchestrator.notifications import NotificationService, RunContext, StepNotification

class SlackNotificationService(NotificationService):
    def __init__(self, webhook_url: str):
        self._webhook_url = webhook_url
        self._active = False
    
    def start(self, context: RunContext) -> None:
        self._active = True
        # Post "workflow started" message to Slack
    
    def stop(self) -> None:
        self._active = False
        # Post "workflow completed" message to Slack
    
    def notify_failure(self, notification: StepNotification) -> None:
        if not self._active:
            return
        # Format and POST failure message to webhook
        message = {
            "text": f"❌ Step {notification.step_id} failed",
            "blocks": [
                {
                    "type": "section",
                    "text": {
                        "type": "mrkdwn",
                        "text": f"*Workflow:* {notification.workflow_name}\n"
                                f"*Run ID:* {notification.run_id}\n"
                                f"*Error:* {notification.last_error}"
                    }
                }
            ]
        }
        requests.post(self._webhook_url, json=message)
    
    def notify_human_input(self, notification: StepNotification) -> None:
        if not self._active:
            return
        # Format and POST human-input message to webhook
```

### Disabling Notifications

**Option 1**: Set `enabled: false` in configuration file

**Option 2**: Don't provide a configuration file (defaults to disabled)

**Option 3**: Explicitly pass `NullNotificationService`:
```python
from agent_orchestrator.notifications import NullNotificationService

orchestrator = Orchestrator(
    ...,
    notification_service=NullNotificationService()
)
```

### Testing Notification Logic

```python
from unittest.mock import Mock
from agent_orchestrator.notifications import StepNotification, StepStatus

def test_custom_notification_service():
    service = Mock()
    orchestrator = Orchestrator(..., notification_service=service)
    
    orchestrator.run()
    
    # Verify failure notification was sent
    service.notify_failure.assert_called_once()
    notification = service.notify_failure.call_args.args[0]
    assert notification.step_id == "expected_step"
    assert notification.status == StepStatus.FAILED
