# OpenCode Project Configuration: AGENTS.md and opencode.json

Notes for OpenCode V2, written 2026-12-02.

Short version: use `AGENTS.md` for persistent project guidance, and add
`opencode.json` only when the project needs settings. A no-op `opencode.json`
with just `$schema` is harmless but does nothing.

## `AGENTS.md`: project instructions

`AGENTS.md` is persistent guidance that OpenCode loads automatically. It is the
right place for:

- conventions and file layout
- verification steps, such as running the link checker
- things the agent should not touch
- project-specific terminology or content rules

The official docs recommend committing project instruction files so everyone
working in the repository receives the same guidance.

### Scope and loading

OpenCode loads the global file followed by every `AGENTS.md` from the workspace
directory toward the home directory. For workspaces outside the home directory,
it stops at the project root. Files are combined in this order:

```text
~/.config/opencode/AGENTS.md
packages/web/AGENTS.md
packages/AGENTS.md
AGENTS.md
```

Keep guidance that applies everywhere in the global file, repository-wide
guidance at the project root, and more specific guidance closer to the notes it
covers. OpenCode combines the files and does not resolve conflicts between them.

If a directory has no `AGENTS.md`, OpenCode reads `CLAUDE.md` instead. Without a
global `AGENTS.md`, it reads `~/.claude/CLAUDE.md`.

### Example baseline for a notes repository

```md
# Project instructions

This repository is a Markdown knowledge base of reference notes.

- Keep internal links relative and valid. After adding, moving, or renaming a
  note, run `python3 scripts/check_links.py` (add `--external` to also verify
  external URLs).
- Preserve the DocToc `<!-- START doctoc ... -->` / `<!-- END doctoc ... -->`
  blocks. Regenerate them instead of editing the TOC by hand.
- Never rename or move a note without updating every inbound link.
- Keep edits focused; don't rewrite unrelated content.
- Preserve citations and source links when editing.
- Follow the existing folder structure and filename style of the surrounding
  notes.
```

## `opencode.json`: project settings

Project configuration is for settings, not prose. Create a project config only
when you have a real need, such as:

- a project-specific default model or agent
- permissions or policies for this repository
- MCP servers, commands, agents, or skills specific to the project
- formatter, watcher, or compaction overrides

Otherwise, keep personal preferences in the global configuration:

```text
~/.config/opencode/opencode.jsonc
```

### Format and locations

OpenCode supports JSON and JSONC. JSONC allows comments and trailing commas.
Add the schema for editor validation and set only the options you need:

```jsonc title="opencode.jsonc"
{
  "$schema": "https://opencode.ai/config.json"
}
```

Project configuration can live in either of these forms:

```text
/home/user/projects/my-app/opencode.json(c)
/home/user/projects/my-app/.opencode/opencode.json(c)
```

Machine-wide configuration lives in the system directory:

| Platform | Directory                               |
| -------- | --------------------------------------- |
| macOS    | `/Library/Application Support/opencode` |
| Linux    | `/etc/opencode`                         |
| Windows  | `%ProgramData%\opencode`                |

### Precedence

OpenCode searches from the current directory to the filesystem root. It first
merges direct `opencode.json(c)` files from the farthest directory to the
closest, then merges files inside `.opencode` directories in the same order.
This means every discovered `.opencode` config overrides every direct config.
Settings from different files are combined; conflicting settings use the
higher-precedence file.

From lowest to highest precedence:

1. `~/.config/opencode/opencode.json`
2. Project `opencode.json`
3. `.opencode/opencode.json`
4. System config, such as `/Library/Application Support/opencode/opencode.json`

Use one form throughout a directory tree unless you need the layering.

### Secrets

Use variable substitution instead of inline secrets. Environment variables and
file contents can be referenced inside JSON strings:

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "providers": {
    "anthropic": {
      "settings": {
        "apiKey": "{env:ANTHROPIC_API_KEY}"
      }
    }
  }
}
```

`{file:path/to/file}` substitutes the contents of a file. Relative paths resolve
against the config file directory, and `~/` resolves from your home directory.

## Recommendation

1. Add and commit a short `AGENTS.md` tailored to the repository.
2. Skip `opencode.json` until a concrete setting is needed.
3. For consistency across projects, put shared preferences in the global
   config and shared guidance in a global `AGENTS.md`.

## References

- Instructions and `AGENTS.md`: <https://opencode.ai/docs/instructions/>
- Configuration and precedence: <https://opencode.ai/docs/config/>
- Policies: <https://opencode.ai/docs/policies/>
- Context, sessions, and compaction: [opencode-context.md](opencode-context.md)
