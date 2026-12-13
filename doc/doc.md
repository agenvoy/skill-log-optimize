# skill-log-optimize - Documentation
Last updated: 2026-12-14

> Back to [README](../README.md)

## Prerequisites

- An AI coding agent supporting `SKILL.md` (such as Agenvoy, Claude Code, or compatible tools)
- For Go projects: `gofmt` and the project's build/test toolchain for post-edit verification
- If the target Go project depends on `github.com/pardnchiu/go-pkg`, messages are generated automatically via `utils/msg`

## Installation

### Via Git Clone

```bash
git clone https://github.com/agenvoy/skill-log-optimize.git ~/.claude/skills/log-optimize
```

### Manual Setup

Place this repository inside your agent's skills directory (for example `~/.claude/skills/log-optimize/` or `~/.config/agenvoy/skills/log-optimize/`) and ensure `SKILL.md` is at the root.

## Usage

### Basic

Pass a single file or directory path to recursively standardize error and log messages within that scope:

```text
/log-optimize internal/agents/sudo/password.go
```

```text
/log-optimize internal/tools/file
```

### Advanced

Pass multiple paths at once, or trigger via natural language (when omitted, the skill targets files currently discussed in the conversation and asks for a path if none can be identified):

```text
/log-optimize internal/agents internal/runtime/routes
```

```text
Standardize error and log messages in this package
```

### Rewrite Examples (Standard Library)

```go
// Before
return fmt.Errorf("model not found: %s", name)
// After
return fmt.Errorf("[Not found] model: %q", name)

// Before: wrapping a third-party error without a label
return fmt.Errorf("failed to parse config: %w", err)
// After
return fmt.Errorf("[Invalid] json: Unmarshal: %w", err)

// Before: wrapping an internal error that already carries a label
return fmt.Errorf("load session: %w", err)
// After: keep unchanged to avoid duplicate labels
return fmt.Errorf("load session: %w", err)

// Before: structured log message
slog.Warn("provider unhealthy", slog.String("name", p))
// After: preserve log level and attrs
slog.Warn("[Unavailable] provider: health check failed", slog.String("name", p))
```

### Rewrite Examples (Go Projects with `github.com/pardnchiu/go-pkg`)

```go
import "github.com/pardnchiu/go-pkg/utils/msg"

// Create a new labeled error
return msg.New(msg.NotFound, "model", "%q", name)

// Wrap an unlabeled underlying error (pass "" when target is omitted)
return msg.Wrap(msg.Invalid, "json: Unmarshal", "", err)

// Wrap an already-labeled underlying error
return msg.Trace("session: Load", id, err)

// Emit a structured log message
slog.Warn(msg.Text(msg.Internal, "session/config: Save"), slog.String("error", err.Error()))
```

## CLI Reference

### Invocation Syntax

| Command | Description |
|---|---|
| `/log-optimize <PATH>...` | Process only the specified files or directories (recursively) |
| `/log-optimize` | Target files currently discussed in the conversation, or ask for paths if unclear |

### Message Format Rules

Every message follows `[<Label>] <target>: <reason>`:

| Part | Rule | Example |
|---|---|---|
| `<Label>` | Must be one of the ten fixed labels; never invent synonyms | `[Not found]` |
| `<target>` | Failing parameter, resource, file, or call site (`<source>: <func>` with colon) | `model`, `tools/file/boundary: Resolve`, `json: Unmarshal` |
| `<reason>` | Concrete values first; avoid vague words like `failed` or `error occurred` | `"gpt-x"`, `413 > 256 KiB` |

### Ten Fixed Labels

| Label | `go-pkg/utils/msg` Constant | When to Use |
|---|---|---|
| `Invalid` | `msg.Invalid` | Invalid argument/format, missing required field, illegal enum |
| `Not found` | `msg.NotFound` | Target resource does not exist |
| `Denied` | `msg.Denied` | Permission, sandbox, rejected confirmation, missing credential |
| `Conflict` | `msg.Conflict` | Already exists, locked, state/version mismatch |
| `Limit` | `msg.Limit` | Size/count/quota exceeded, retries exhausted |
| `Unavailable` | `msg.Unavailable` | Unreachable, health check failed, rate-limited, cooldown, no available resource |
| `Timeout` | `msg.Timeout` | Operation timed out |
| `Upstream` | `msg.Upstream` | Non-transient external service error or unparseable response |
| `Canceled` | `msg.Canceled` | Context canceled or user aborted |
| `Internal` | `msg.Internal` | Unexpected internal application state |

### Non-Modification Boundaries & Verification

- **Untouched**: control flow, return values, sentinel errors and types used by `errors.Is`/`errors.As`, log levels and attrs, and existing code identifiers or filenames.
- **Needs Review**: messages matched by tests or external string comparisons are listed in the report for user decision.
- **Verification**: greps all `errors.New(`, `fmt.Errorf(`, `slog.`, and `log.` calls in scope to verify format and prevent duplicate `%w` labels; runs `gofmt -w`, build, and tests for Go code, then stops without extra refactoring or committing.
