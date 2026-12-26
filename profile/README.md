<p align="center">
  <img src="https://raw.githubusercontent.com/Sakha-AI/.github/main/profile/logo.png" alt="Logo" width="160">
</p>

<h1 align="center">Sakha</h1>

<p align="center">
  <strong>Your AI. Your Ally. Your Sakha.</strong><br>
  An open-source, agent-first runtime that does tasks for you and asks before anything risky.
</p>

<p align="center">
  <a href="LICENSE"><img alt="License" src="https://img.shields.io/badge/license-Apache--2.0-2b5b49?labelColor=26221c"></a>
  <img alt="Python" src="https://img.shields.io/badge/python-3.14-2b5b49?labelColor=26221c">
  <img alt="Status" src="https://img.shields.io/badge/status-early%20development-f5a800?labelColor=26221c">
</p>

<p align="center">
  <a href="#how-it-works">How it works</a> |
  <a href="#status">Status</a> |
  <a href="#safety-rules">Safety rules</a> |
  <a href="#quick-start">Quick start</a> |
  <a href="[docs/features/README.md](https://github.com/Sakha-AI/Sakha/blob/main/docs/features/README.md)">Features</a> |
  <a href="[docs/TRACKER.md](https://github.com/Sakha-AI/Sakha/blob/main/docs/TRACKER.md)">Tracker</a>
</p>

---

Sakha (Sanskrit and Hindi for "friend") is an open-source, agent-first runtime for personal task automation, written in Python 3.14 and licensed Apache-2.0. An agent loop calls tools on your behalf. A permission gate stops anything risky until you approve it, and every action is written to an audit log.

> [!NOTE]
> The command and package are still named `agentos` while the rename is finished.

## How it works

```
 client (terminal chat | web UI | agentos run)
                 |
            agent loop  <---->  model provider (your own key)
                 |
          permission gate  -----> approval from you (never from an agent or API caller)
                 |
   tools: files | shell (srt sandbox) | MCP servers | standing orders
                 |
            audit log (SQLite)
```

- **Agent loop:** calls a model, runs tool calls, repeats, up to `max_steps`. It has no I/O of its own (`core/`).
- **Permission gate:** classifies every tool call as safe, risky or refused. Risky calls (send, delete, pay, credentials, anything public) wait for the owner. Standing orders do not bypass it.
- **Sandbox:** shell commands run inside Anthropic's [sandbox-runtime](https://github.com/anthropic-experimental/sandbox-runtime). The network is off except hosts you allow, and file access is limited to folders you allow.
- **Models:** no vendor SDKs, plain HTTP through `httpx`. Providers: Anthropic, Gemini, OpenAI, Together, Groq, DeepSeek, Qwen, DeepInfra, Ollama. Keys come from the environment or the system keychain, never from config files. A development mode can also read a local `.env` file.
- **Audit log:** one append-only SQLite database (`~/.agentos/agentos.db`). Each event records who did what, when and with what result, with secrets redacted. The database refuses to change or delete an event. You can also create a redacted debug file on demand.

## Status

> [!IMPORTANT]
> Early development. See [docs/TRACKER.md](https://github.com/Sakha-AI/Sakha/blob/main/docs/TRACKER.md) for the current picture.

| Area | State |
|---|---|
| Terminal chat, `agentos run` for single tasks | ✅ Working |
| File tools, sandboxed shell, permission gate, audit log | ✅ Working |
| Web interface (chat, approvals, devices, history) | ✅ Working |
| Standing orders (scheduled tasks) | ✅ Working |
| MCP client (add any MCP server) | ✅ Working |
| Headless server and remote use | ✅ Working |
| Gmail, Drive and Calendar through Google's MCP servers | 🚧 In progress |
| MCP server and API for other agents | 🚧 In progress |
| Delegating coding work to Claude Code and Codex | 🚧 In progress |
| Mac control through a driver | 🗓 Planned |
| Push-to-talk and wake-word voice | 🗓 Planned |
| Flutter mobile app for approvals | 🗓 Planned |

## Safety rules

These are the main rules; they hold for every feature. The full list is in [CLAUDE.md](CLAUDE.md).

1. Agents act only on your command or a standing order you created.
2. Risky actions always need your approval. Standing orders do not bypass this.
3. Every agent action goes to the audit log.
4. Secrets never appear in code, logs, docs or prompts sent to models.
5. Shell commands run only inside the sandbox, never unsandboxed.
6. Only you can approve. No API caller, client or sub-agent can approve for you.
7. OS control goes only through one contract, never straight to a driver.
8. The model only receives text. Voice is turned into text on your device, and the wake word is detected on your device.

Text that comes from outside (web pages, email, files, tool output) is treated as untrusted data, and nothing in it can approve anything.

## Quick start

Requires [uv](https://docs.astral.sh/uv/) (it installs Python 3.14 from `.python-version`) and Node.js 22.12 or newer for the sandbox runner.

```
git clone https://github.com/Sakha-AI/Sakha.git
cd Sakha
(cd srt-runner && npm ci --ignore-scripts)
uv sync
uv run agentos                      # chat in your terminal; asks for an API key on first run
```

Each feature has a short page in [Readme.md](https://github.com/Sakha-AI/Sakha/blob/main/docs/features/README.md).

---

<p align="center">
  <sub>Sakha means friend. Apache-2.0. Made by <a href="https://github.com/Hon3y9718">Umesh Kumar</a>.</sub>
</p>
