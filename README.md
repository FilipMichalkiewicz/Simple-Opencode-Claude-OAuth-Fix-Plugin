# claude-token-sync

OpenCode plugin that syncs your Claude Max OAuth tokens automatically. When opencode hits a 429 or auth error, the plugin pulls fresh tokens from Claude Code's credential store and updates opencode on the fly.

Works on **macOS**, **Windows**, and **Linux**.

## Prerequisites

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) installed and logged in
- [OpenCode](https://opencode.ai) >= 1.2.x installed

## How credentials are read per platform

| Platform | Source | Location |
|----------|--------|----------|
| **macOS** | Keychain (primary), file (fallback) | Keychain entry `"Claude Code-credentials"`, fallback `~/.claude/.credentials.json` |
| **Windows** | File | `%USERPROFILE%\.claude\.credentials.json` |
| **Linux** | File | `~/.claude/.credentials.json` |

On all platforms, if `CLAUDE_CONFIG_DIR` is set, the file is read from `$CLAUDE_CONFIG_DIR/.credentials.json` instead.

---

## Step 1 - Log in to Claude Code

```bash
claude /login
```

Verify credentials exist:

**macOS**
```bash
security find-generic-password -s "Claude Code-credentials" -w | head -c 80
```

**Windows (PowerShell)**
```powershell
Get-Content "$env:USERPROFILE\.claude\.credentials.json" | Select-Object -First 1
```

**Linux**
```bash
head -c 80 ~/.claude/.credentials.json
```

You should see JSON starting with `{"claudeAiOauth":{"accessToken":...`.

---

## Step 2 - Ensure the plugin dependency exists

OpenCode needs `@opencode-ai/plugin` to load TypeScript plugins.

Check if the file already exists:

**macOS / Linux**
```bash
cat ~/.config/opencode/package.json
```

**Windows (PowerShell)**
```powershell
Get-Content "$env:USERPROFILE\.config\opencode\package.json"
```

If it doesn't exist or is missing the dependency, create it:

**macOS / Linux**
```bash
mkdir -p ~/.config/opencode
cat > ~/.config/opencode/package.json << 'EOF'
{
  "dependencies": {
    "@opencode-ai/plugin": "1.2.27"
  }
}
EOF
```

**Windows (PowerShell)**
```powershell
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.config\opencode" | Out-Null
@'
{
  "dependencies": {
    "@opencode-ai/plugin": "1.2.27"
  }
}
'@ | Set-Content "$env:USERPROFILE\.config\opencode\package.json"
```

---

## Step 3 - Install the plugin

Copy `claude-token-sync.ts` into the global plugins directory.

**macOS / Linux**
```bash
mkdir -p ~/.config/opencode/plugins
cp claude-token-sync.ts ~/.config/opencode/plugins/
```

**Windows (PowerShell)**
```powershell
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.config\opencode\plugins" | Out-Null
Copy-Item claude-token-sync.ts "$env:USERPROFILE\.config\opencode\plugins\"
```

OpenCode automatically loads all `.ts`/`.js` files from the plugins directory on startup.

---

## Step 4 - Restart OpenCode

Quit and relaunch opencode. On startup you should see in the logs:

```
[claude-token-sync] Initializing (darwin)...
[claude-token-sync] Tokens synced (credentials -> auth.json + SDK)
```

The platform in parentheses will show `darwin`, `win32`, or `linux`.

---

## What the plugin does

| Trigger | Action |
|---|---|
| **opencode starts** | Reads Claude tokens from credential store, writes to `auth.json`, updates opencode via SDK |
| **session.error with 429/401** | Re-reads tokens and refreshes opencode live |
| **new session created** | Checks if tokens drifted since last sync, updates if needed |
| **token about to expire (<5 min)** | Attempts `claude /login --auto` to refresh, then syncs |

The plugin has a 30-second cooldown between refreshes to avoid spam.

---

## How it works

```
Claude Code (/login)
       |
       v
Credential store (Keychain on macOS, .credentials.json on Windows/Linux)
       |
       v
Plugin reads on startup / on 429 error / on new session
       |
       v
~/.local/share/opencode/auth.json  +  client.auth.set() SDK call
```

Claude Code stores tokens as:

```json
{
  "claudeAiOauth": {
    "accessToken": "sk-ant-oat01-...",
    "refreshToken": "sk-ant-ort01-...",
    "expiresAt": 1774286391641
  }
}
```

The plugin maps these to opencode's auth format:

```json
{
  "anthropic": {
    "type": "oauth",
    "access": "sk-ant-oat01-...",
    "refresh": "sk-ant-ort01-...",
    "expires": 1774286391641
  }
}
```

---

## Errors detected

The plugin triggers a token refresh when `session.error` contains any of:

- `429`, `rate limit`, `too many requests`
- `401`, `unauthorized`, `authentication`
- `invalid_token`, `invalid bearer token`, `token expired`, `overloaded`

---

## Uninstall

**macOS / Linux**
```bash
rm ~/.config/opencode/plugins/claude-token-sync.ts
```

**Windows (PowerShell)**
```powershell
Remove-Item "$env:USERPROFILE\.config\opencode\plugins\claude-token-sync.ts"
```

Your `auth.json` is left untouched.

---

## Troubleshooting

**Plugin not loading**
- Confirm the file is in the plugins directory
- Confirm `package.json` has `@opencode-ai/plugin` in dependencies
- Restart opencode

**"No credentials found" on startup**
- Run `claude /login` and complete the OAuth flow
- On Windows/Linux, confirm `~/.claude/.credentials.json` exists
- On macOS, confirm `security find-generic-password -s "Claude Code-credentials" -w` returns data

**Tokens sync but still getting errors**
- Your Claude Max subscription may have hit its actual usage limit
- Wait a few minutes and retry
- Run `claude /login` again to get a fully fresh token

**Custom config directory**
- If you set `CLAUDE_CONFIG_DIR`, the plugin reads from `$CLAUDE_CONFIG_DIR/.credentials.json` instead of `~/.claude/.credentials.json`
