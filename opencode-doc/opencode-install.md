# Install and configure OpenCode on macOS using the DMG

Notes for OpenCode V2 on macOS, written 2026-12-02.

## 1. Install the DMG

1. Download the macOS `.dmg` from [opencode.ai/docs](https://opencode.ai/docs/).
2. Choose the right build for your Mac:
   - Apple silicon
   - Intel
3. Open the DMG and drag **OpenCode.app** into `/Applications`.
4. Launch OpenCode from Applications.
5. If macOS blocks it, right-click/Control-click **OpenCode.app** → **Open**.

This installs the desktop app at:

```bash
/Applications/OpenCode.app
```

You do **not** need a `~/.opencode` directory for the DMG install.

---

## 2. Add the bundled CLI to your PATH

The DMG app includes a CLI binary here:

```bash
/Applications/OpenCode.app/Contents/Resources/opencode-cli
```

Create a symlink so you can run `opencode` from a terminal:

```bash
mkdir -p "$HOME/.local/bin"
ln -sf "/Applications/OpenCode.app/Contents/Resources/opencode-cli" "$HOME/.local/bin/opencode"
```

Verify the symlink and PATH resolution with:

```bash
which opencode
opencode --version
```

Expected result:

```text
/Users/<you>/.local/bin/opencode
opencode vX.Y.Z
```

If `which opencode` returns nothing, add this to `~/.zshrc`:

```bash
export PATH="$HOME/.local/bin:$PATH"
```

Then reload:

```bash
source ~/.zshrc
```

---

## 3. Authenticate a model provider

OpenCode needs access to a model provider. You do **not** need an OpenCode
account just to use OpenCode with a normal provider.

Run:

```bash
opencode auth login
```

Or launch OpenCode and use:

```text
/connect
/models
```

Examples of provider setup:

- OpenAI API key or ChatGPT sign-in
- Anthropic/Claude credentials
- OpenRouter API key
- GitHub Copilot sign-in
- Local Ollama models
- OpenCode Go, if you subscribe through the Console

After connecting a provider, choose a model with:

```text
/models
```

---

## 4. Do you need an OpenCode account?

Only if you want to use OpenCode’s hosted services:

| Use case | OpenCode account needed? |
|---|---:|
| Use OpenCode locally with OpenAI, Anthropic, OpenRouter, Ollama, etc. | No |
| Use IntelliJ via ACP with a provider already configured in OpenCode | No |
| Use OpenCode Go | Yes |
| Use OpenCode Console API / `oc_sk_...` API key | Yes |

For OpenCode Go or Console:

1. Sign in at [opencode.ai/console](https://opencode.ai/console).
2. Subscribe to Go or add credits if needed.
3. In OpenCode, run:

   ```text
   /connect
   ```

4. Choose **OpenCode** and sign in with your OpenCode account.

For an OpenCode Console API key:

1. Open the [Console](https://opencode.ai/console).
2. Go to **Account → Personal API keys**.
3. Click **Add API key**.
4. Copy the `oc_sk_...` key when shown — it is only displayed once.

---

## 5. Configure IntelliJ to use OpenCode via ACP

OpenCode supports ACP, the Agent Client Protocol. In IntelliJ, add an
ACP/agent server with:

- **Command:**

  ```bash
  /Applications/OpenCode.app/Contents/Resources/opencode-cli
  ```

  or, if `opencode` is on the PATH seen by GUI apps:

  ```bash
  opencode
  ```

- **Args:**

  ```bash
  acp
  ```

- **Working directory:** the project root; IntelliJ usually sets this.

Equivalent config shape:

```json
{
  "command": "/Applications/OpenCode.app/Contents/Resources/opencode-cli",
  "args": ["acp"]
}
```

If IntelliJ asks for an API key for the connected agent:

- For ACP, OpenCode itself does **not** need an API key.
- Authenticate OpenCode separately with `opencode auth login` or `/connect`.
- If the field is optional, leave it blank.
- If IntelliJ requires a value, the local ACP agent ignores it; a placeholder is
  usually sufficient.
- Only enter an `oc_sk_...` key if IntelliJ is specifically connecting to
  OpenCode Console/Go, not the local ACP agent.

---

## 6. Troubleshooting

If IntelliJ cannot find `opencode`, use the absolute path:

```bash
/Applications/OpenCode.app/Contents/Resources/opencode-cli
```

If IntelliJ reports invalid ACP output or the process exits immediately, add
logging args:

```bash
--print-logs acp
```

So the full command config becomes:

```json
{
  "command": "/Applications/OpenCode.app/Contents/Resources/opencode-cli",
  "args": ["--print-logs", "acp"]
}
```

Do not run `opencode acp` directly in a normal terminal expecting a chat UI — it
waits for ACP messages from an editor or client and may look stuck. That is
normal.

## References

- Installation downloads: <https://opencode.ai/docs/>
- ACP and the CLI: <https://opencode.ai/docs/cli/acp/>
- Sessions and the background service: [opencode-sessions.md](opencode-sessions.md)
- Project configuration: [opencode-configuration.md](opencode-configuration.md)
