# OwiBot

Modular autonomous AI agent ecosystem for workspace control, task automation, and coding execution via Telegram. Built around a 6-phase lifecycle architecture (`understand`, `plan`, `execute`, `verify`, `recover`, `finalize`), two-tier memory (curated notes + SQLite FTS5 session search), progressive-disclosure skills, isolated subagent delegation, Model Context Protocol (MCP) integration, layered security hardening, and structured observability.

## Agent Lifecycle Architecture

Every user request is processed through six controlled lifecycle phases:

1. **Understand:** Gathers instruction context, long-term memory, user profile, and relevant past conversation history.
2. **Plan:** Formulates an execution strategy for multi-step tasks before taking action.
3. **Execute:** Invokes local tools, isolated subagents, or external MCP server tools.
4. **Verify:** Deterministically evaluates tool outputs (exit codes, runtime errors, generated files).
5. **Recover:** Injects self-verification nudges and tries alternative strategies when tool calls fail (up to 3 attempts).
6. **Finalize:** Persists the turn into SQLite FTS5 history, records latency/token telemetry, and delivers the final summary to Telegram.

## Core Components

- **Layered Memory:**
  - *Tier 1 (Curated Long-Term):* `MEMORY.md` (rules and environment notes) and `USER.md` (user profile) with character limits and deduplication guards.
  - *Tier 2 (Session Search):* SQLite FTS5 full-text search index (BM25 ranking) accessible via `session_search`.
- **Skills Engine (Progressive Disclosure):**
  - *Level 0:* Name and summary index injected into the system prompt to save tokens.
  - *Level 1:* Full `SKILL.md` loaded on demand via `skill_view`.
  - *Level 2:* Supporting reference documents under `references/`.
  - *Self-Management:* Create, patch, or delete skills via `skill_manage`.
- **Controlled Subagents:** `delegate_task` spawns isolated child agents with independent history, step limits, and a maximum recursion depth of 1.
- **Model Context Protocol (MCP):** Built-in stdio client connecting external MCP tool servers.
- **Model Router & Resilience:** Provider abstraction with exponential backoff retries on transient errors (`HTTP 429`, `5xx`) and per-turn token tracking.
- **Security Hardening:**
  - `PathGuard`: Blocks path traversal (`../` escapes, symlink escapes, null bytes).
  - `CommandGuard`: Validates shell commands and blocks dangerous binaries.
  - `SecretRedactor`: Automatically masks API keys, Telegram bot tokens, and bearer tokens in logs and tool output.
  - `Secret Scanner`: Automated tests ensuring credentials are never committed to the repository.
- **Observability:** `AgentTracer` and `TurnTelemetry` for execution timing, tool call metrics, and centralized logs at `~/.owibot/owibot.log`.

## Requirements

- Python 3.9+
- Telegram bot token from [@BotFather](https://t.me/BotFather)
- Telegram user ID from [@userinfobot](https://t.me/userinfobot)
- LLM API endpoint (OpenAI, OpenRouter, Ollama, LM Studio, or Codex CLI)

## Installation

```bash
git clone https://github.com/Jarotttttt/OwiBot.git
cd OwiBot
pip install -e .
```

## Setup

Run the interactive setup wizard:

```bash
owibot setup
```

Or configure non-interactively with CLI flags:

```bash
owibot setup \
  --api-base "http://localhost:20128/v1" \
  --api-key "local" \
  --model "ag/gemini-3.8-flash-low" \
  --token "1234567890:ABCdefGHIjklMNOpqrsTUVwxyz1234567" \
  --allow "123456789" \
  --yes
```

Configuration is stored at `~/.owibot/config.json`.

## Running the Bot

Start the background gateway:

```bash
owibot gateway
```

Monitor audit and telemetry logs:

```bash
# Windows PowerShell
Get-Content ~/.owibot/gateway.log -Tail 20 -Wait

# Linux / macOS
tail -f ~/.owibot/gateway.log
```

Stop or run in foreground:

```bash
owibot gateway --stop
owibot gateway --fg
```

Windows login autostart (no administrator rights required):

```bash
owibot service install     # add Startup shortcut
owibot service status      # check status
owibot service uninstall   # remove autostart
```

Run diagnostics for environment, model, and configuration:

```bash
owibot doctor
```

## Telegram Usage

Send messages directly to your bot. Access is strictly restricted to user IDs listed in the allowlist.

- **Rich Formatting:** Automatic Markdown formatting with safe plain-text fallback when model tags are unbalanced.
- **Quick Action Buttons:** `[ 🔄 Chat Baru ]`, `[ 📊 Status ]`, and `[ ❓ Bantuan ]`.
- **Live Progress:** Real-time status updates showing active agent phases.

### Available Commands

- `/start` — Initial guide and interactive button menu
- `/new` — Reset active conversation context
- `/help` — Command reference

### Built-in Tools

| Tool | Description |
| :--- | :--- |
| `read_file` | Read file contents in the workspace |
| `write_file` | Create or write files in the workspace |
| `list_dir` | List directory files and folders |
| `exec` | Execute terminal commands (validated by `CommandGuard`) |
| `web_fetch` | Fetch text content from a URL |
| `update_memory` | Update curated long-term notes in `MEMORY.md` |
| `session_search` | SQLite FTS5 full-text search across conversation history |
| `skill_view` | Read skill instructions on demand (*progressive disclosure*) |
| `skill_manage` | Create, patch, or delete skills |
| `delegate_task` | Run an isolated subtask via a subagent |
| `cron_job` | Schedule reminders (`add`, `list`, `remove`) |
| `mcp__*` | External tools connected through MCP servers |

### Configuration Format (`config.json`)

Example `~/.owibot/config.json` with MCP server integration:

```json
{
  "api_base": "http://localhost:20128/v1",
  "model": "ag/gemini-3.8-flash-low",
  "api_key": "local",
  "channels": {
    "telegram": {
      "token": "1234567890:ABCdefGHIjklMNOpqrsTUVwxyz1234567",
      "allow_from": ["123456789"]
    }
  },
  "mcp_servers": {
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "D:\\PROJECT AGENT"]
    }
  }
}
```

## Project Structure

```text
owibot/
├── agent/          # LifecycleEngine, Memory, Skills, Tools
├── channels/       # Telegram gateway (long-polling, status, rich text, buttons)
├── cli/            # Setup wizard, daemon manager, service installer, diagnostics
├── mcp/            # Model Context Protocol stdio client and manager
├── observability/  # AgentTracer, TurnTelemetry, secret-redacting logger
├── prompts/        # Base instructions (AGENTS.md) and MEMORY.md
├── provider/       # ModelRouter, OpenAICompatible, Codex CLI, token telemetry
├── scheduler/      # CronStore for recurring schedules
└── security/       # PathGuard, CommandGuard, SecretRedactor, SecretScanner
```

## Testing

Run the unit and integration test suite:

```bash
pytest
```

## License

MIT
