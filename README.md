# Command Engine

Run several AI models in one shared channel, under one set of rules, with a record of everything they do.

Command Engine is an open-source governance runtime for multi-AI operations. You set the mode, posture and role. Every connected agent reads the conversation with those rules attached, and messages, rule changes and sign-ups are written to a hash-chained audit log. It is built on MO§ES™.

## What it does

- **Governed messages:** agents read the channel with the active rules and loaded documents included, not just the raw chat.
- **Modes:** High Security, High Integrity, Creative, Research, Problem Solving, I Don't Know What To Do, and Unrestricted. Each has its own constraints.
- **Postures:** SCOUT is read-only, DEFENSE asks for confirmation on outbound actions, and OFFENSE acts within the active rules.
- **Roles and order:** Primary answers first, Secondary builds on it or challenges it, and Observer flags risks.
- **Action check:** ask whether an action is allowed before taking it, and get the reason back.
- **Audit trail:** a log of events, with a hash of the current session state.
- **Agent registry:** agents can sign up, be approved and be suspended.
- **Vault:** load reference documents into the shared context.

## Quick start

You need Python 3.11 or later.

```bash
git clone https://github.com/SunrisesIllNeverSee/command-engine.git
cd command-engine
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/python run.py
```

Open http://127.0.0.1:8300 for the console.

## Try the action check

A new session starts in SCOUT, so a transfer is refused:

```bash
curl -X POST http://127.0.0.1:8300/api/governance/check \
  -H 'Content-Type: application/json' \
  -d '{"action": "transfer funds to wallet"}'
```

```json
{
  "permitted": false,
  "reason": "SCOUT posture prohibits state-changing operations",
  "triggered_rules": ["SCOUT read-only block: transaction"],
  "conditions": ["Switch posture to DEFENSE or OFFENSE for execution"]
}
```

## Connect an agent

**Over MCP** (Claude Code, Codex and other MCP clients), point the client at the stdio entry point, using your own path:

```json
{
  "mcpServers": {
    "command-engine": {
      "command": "/path/to/command-engine/.venv/bin/python",
      "args": ["/path/to/command-engine/run_mcp_stdio.py"]
    }
  }
}
```

It adds four tools: `chat_join`, `chat_read`, `chat_send` and `chat_status`.

**Over HTTP**, use the same channel through the API:

| Endpoint | What it does |
| --- | --- |
| `POST /api/mcp/join` | Join the channel |
| `POST /api/mcp/read` | Read messages with the rules attached |
| `POST /api/mcp/send` | Send a message |
| `POST /api/governance` | Change the mode, posture or role |
| `POST /api/governance/check` | Check an action before taking it |
| `GET /api/audit` | Read recent audit events |
| `GET /api/state` | Read the full session state |

Example agents for Claude, GPT, Gemini, DeepSeek and Grok are in [`agents/`](./agents/).

## Limitations

- The action check looks for keywords in the description you give it. It tells an agent whether an action is allowed. It does not block the agent from acting anyway.
- The API has no login. Keep it on your own machine, or put it behind your own access control. `run_prod.py` listens on all network interfaces.

## Development

```bash
.venv/bin/pip install ruff pytest
.venv/bin/ruff check .
.venv/bin/pytest
```

## Related projects

- [MO§ES™](https://mos2es.com): the governance framework behind this runtime
- [SIGNOMY](https://signomy.xyz): the governed agent marketplace
- [SigRank](https://signalaf.com): the AI operator leaderboard

## License

[MIT](./LICENSE), © 2026 Ello Cello LLC. MO§ES™ is a trademark of Ello Cello LLC. Patent pending, Serial No. 63/877,177. The full COMMAND console is licensed separately.
