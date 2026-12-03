# How OpenCode Context and Sessions Work

Notes for OpenCode V2, written 2026-12-02.

## What the model sees

A session is a self-contained conversation. On each turn, the model receives:

- the system prompt and instruction files such as `AGENTS.md`
- the messages in the current session
- files attached with `@` (optionally with line ranges, e.g. `@src/file.ts#20-45`)
- output from shell commands run with `!`
- results from tools used during the session

It does **not** automatically see other sessions. Each session also has its own
working directory. A new session starts in the directory where OpenCode was
launched, unless configured otherwise.

## Context window and compaction

The model has a finite context window. OpenCode compacts automatically by
default when the conversation approaches the limit:

- older conversation is replaced with a structured summary
- roughly the most recent 15,000 tokens are kept verbatim
- earlier messages remain stored in the database, but are no longer sent to the
  model
- summaries are lossy; increase `keep.tokens` when exact recent details matter

Default configuration:

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "compaction": {
    "auto": true,
    "keep": { "tokens": 15000 }
  }
}
```

Summary content covers the objective and requirements, decisions, completed and
active work, blockers and next moves, and relevant files. Automatic compaction
can be disabled with `compaction.auto: false`; manual compaction still works
through the API.

## Sessions

- `/new` (`Ctrl+X`, then `N`) starts a fresh conversation for a separate task.
- `/sessions` (`Ctrl+X`, then `L`) returns to an existing session.
- `Ctrl+O` opens recent sessions and projects.
- `/undo` reverts the latest message and the work that followed it.
- `/redo` restores reverted work.

Sessions persist and can be reopened after quitting the TUI. Closing a tab
(`Ctrl+X`, then `W`) only closes the UI view; it does not delete the session.
Sessions are separate, so context from one is not inherited by another.

A local background service owns the session store, so a session outlives the
client that created it. See [opencode-sessions.md](opencode-sessions.md) for how
clients, the service, and sessions relate.

## Local storage and logs

On macOS, session history is stored in a local SQLite database:

```text
~/.local/share/opencode/opencode.db
```

Set `OPENCODE_DB` to use a different location. Diagnostic logs are written to:

```text
~/.local/share/opencode/log/opencode.log
```

Logs can contain prompts and file contents, so treat them as sensitive when
sharing diagnostics. OpenTelemetry export is off unless an OTEL endpoint is
explicitly configured. Local storage is separate from model inference: prompts
are still sent to the configured model provider to generate responses.

## Practical tips

- Start unrelated work with `/new` to keep the context window focused.
- Use `/btw <question>` for side questions that should not be added to the
  conversation.
- Attach specific files with `@` instead of relying on broad context.
- Use `!` for shell output you want the model to see.
- Save important conclusions outside the session if you may need them in a
  different session later.

## References

- TUI, sessions, and commands: <https://opencode.ai/docs/cli/tui/>
- Sessions and command reference: [opencode-sessions.md](opencode-sessions.md)
- Compaction: <https://opencode.ai/docs/compaction/>
- Troubleshooting, logs, and database location: <https://opencode.ai/docs/troubleshooting/>
- Configuration: <https://opencode.ai/docs/config/>
