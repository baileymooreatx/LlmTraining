# OpenCode Sessions and Commands

Notes for OpenCode V2, written 2026-12-02.

## What a session is

A session is a self-contained conversation with its own message history and
working directory. The model sees the current session's messages, files attached
with `@`, shell output from `!`, and tool results. It does not automatically see
other sessions.

Sessions persist and can be reopened after quitting the TUI. A new session does
not inherit context from an existing one, which is why starting fresh for an
unrelated task is useful.

For where session history and logs are stored locally, see
[opencode-context.md](opencode-context.md).

## Service, clients, and sessions

OpenCode V2 runs a local background service, one per user account, started
automatically. Clients connect to it: the TUI, the IDE integration, the web
app, `opencode run`, and SDKs. The service owns sessions, configuration,
plugins, permissions, and tool execution; a client is only a view onto it.

A session is therefore not tied to a terminal or an editor. Quitting a client
ends that run, but the session remains in the database and can be reopened,
including from a different client.

Sessions are rows in the SQLite database, tagged with their project directory.
That directory is how `opencode session list` groups sessions by project, and
what "this session belongs to this repository" means.

Useful commands:

```bash
opencode session list          # sessions for the current directory
opencode -s ses_...            # resume a specific session
opencode -c                    # resume the most recent session
opencode service status        # address of the background service
opencode service restart       # restart it if it is stuck
```

The service is the default, not a requirement: `--standalone` starts a private
server for one run, `--server URL` connects to a specific server, and
`opencode service set disabled true` stops using the shared one.

## Starting and returning to sessions

- `/new` starts a fresh conversation. Shortcut: `Ctrl+X`, then `N`.
- `/sessions` returns to an existing session. Shortcut: `Ctrl+X`, then `L`.
- `Ctrl+O` opens recent sessions and projects together.
- In the sessions list, `Ctrl+A` switches between sessions in the current
  directory and sessions across all projects.

New sessions start in the directory where OpenCode was launched. Set
`session.new_location` to `inherit` in the CLI settings to start them in the
current session's directory instead.

## Tabs

Tabs are enabled by default:

- `Ctrl+Tab` / `Ctrl+Shift+Tab` — move between tabs
- `Ctrl+X`, then `W` — close the current tab
- `Ctrl+Shift+T` — reopen the last closed tab

Closing a tab only closes the UI view. It does not delete the session.

## Common commands

| Command | Action | Shortcut |
| --- | --- | --- |
| `/new` | Start a new session | `Ctrl+X`, then `N` |
| `/sessions` | Switch to an existing session | `Ctrl+X`, then `L` |
| `/models` | Choose a model | `Ctrl+X`, then `M` (or `F2` to cycle) |
| `/agents` | Choose an agent | `Ctrl+X`, then `A` (`Shift+Tab` to cycle) |
| `/undo` | Revert the latest message and the work after it | `Ctrl+X`, then `U` |
| `/redo` | Restore reverted work | `Ctrl+X`, then `R` |
| `/editor` | Edit the current prompt in `$VISUAL`/`$EDITOR` | `Ctrl+X`, then `E` |
| `/btw` | Ask a side question without adding it to the conversation | — |
| `/highlights` | Show recent release highlights | — |

The leader key is `Ctrl+X` by default and can be changed in the keybindings.

## While OpenCode is working

- `Enter` steers the active session.
- `Ctrl+X`, then `Enter` queues a prompt for later.
- `Shift+Enter`, `Ctrl+Enter`, `Alt+Enter`, or `Ctrl+J` adds a new line instead
  of sending.

## Useful habits

- Start each unrelated task with `/new` to keep the context window focused.
- Resume this session with `/sessions` when returning to related work.
- Use `/btw <question>` for quick side questions that should not affect later
  prompts. The answer opens in a dialog; press `C` to copy it.
- Use `/undo` to revert the latest message and the work that followed, then edit
  and resend the prompt.
- Close tabs freely; the sessions remain available in `/sessions`.

## References

- TUI, sessions, tabs, and commands: <https://opencode.ai/docs/cli/tui/>
- CLI settings: <https://opencode.ai/docs/cli/config/>
- Context and compaction: [opencode-context.md](opencode-context.md)
- Project configuration: [opencode-configuration.md](opencode-configuration.md)
