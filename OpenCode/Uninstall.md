# How to Remove OpenCode from a Mac Installation via DMG

When installed from a DMG, we have the **OpenCode Desktop** app (the Electron 
GUI).  

## Remove the Desktop app

1. **Quit** OpenCode Desktop (⌘Q).  
2. Open **Finder → Applications** and drag **OpenCode** to the Trash.
3. Stop opencode processes.  
   `opencode service stop`
   Check **Activity Monitor** for any lingering
   `opencode` process and quit it.
4. (Optional) Clean up the Desktop-only support files. In Finder, press **⌘⇧G**
   and check these paths — delete any that exist:
    - `~/Library/Application Support/ai.opencode.desktop`
    - `~/Library/Caches/@opencode-aidesktop-updater` (~290 MB)
    - `~/Library/Preferences/ai.opencode.desktop.plist`
    - `~/Library/Saved Application State/ai.opencode.desktop.savedState`
    - `~/Library/WebKit/ai.opencode.desktop`

5. **Empty the Trash.**

## What about your sessions and config?

The Desktop app shares its session database, config, and cache with the **CLI**
in these locations:

- `~/.local/share/opencode` — sessions, sign-in, logs
- `~/.config/opencode` — `opencode.json` and settings
- `~/.cache/opencode` — model list cache
- `~/.local/state/opencode` — prompt history, last model

**Leave these alone** if you still use the OpenCode CLI or want to keep your
chat history. If you want *everything* gone, delete those four directories too.

## If you also installed the CLI

That's a separate removal:

```bash
opencode uninstall --dry-run   # preview what it would delete
opencode uninstall             # confirm and remove
```

If the CLI was installed via Homebrew or npm, use the matching command instead
(`brew uninstall opencode` or `npm uninstall -g opencode-ai`).
