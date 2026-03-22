# fleet-status

Zero-inference observability for [OpenClaw](https://github.com/openclaw/openclaw) agent fleets.

No API calls. No LLM inference. Just reads the files that already exist and shows you what's happening.

## Install

```bash
# Clone
git clone https://github.com/user/fleet-status.git
cd fleet-status

# Symlink to PATH
chmod +x fleet-status
ln -sf "$(pwd)/fleet-status" ~/.local/bin/fleet-status
```

## Usage

```bash
# Full status board
fleet-status

# Watch mode (refreshes every 5s)
fleet-status --watch

# Last 4 hours of errors
fleet-status --hours 4

# Only errors
fleet-status --errors-only

# Filter by agent
fleet-status --agents builder,claw

# JSON output (for scripting)
fleet-status --json

# Custom OpenClaw dir
fleet-status --base /path/to/.openclaw
```

## What it reads

| Source | Path | Data |
|--------|------|------|
| Session stores | `~/.openclaw/agents/*/sessions/sessions.json` | Agent sessions, states, models, costs |
| Gateway error log | `~/.openclaw/logs/gateway.err.log` | Timeouts, overflows, lane errors |
| Gateway log | `~/.openclaw/logs/gateway.log` | Session activity |

## Output

```
🔍 Fleet Status — 16:19 AEST (Sun 22 Mar 2026)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

AGENT        STATE     LAST ACTIVE   MODEL               SESSIONS
  claw         idle      2m ago        glm-5-turbo         4
  builder      running   <1m ago       opus                6
  researcher   idle      1h ago        glm-5-turbo         2
  ops          idle      45m ago       glm-5-turbo         2

📋 Recent Sessions (last 10m)
  builder/changelogs.info — Complete Redesign     running  opus             16:13
    └─ build-openclaw-subdomain                   running  codex            16:14

⚠️  Errors (last 1h)
  15:55  builder    1483984123    FailoverError: LLM request timed out (×2)

🔄 Timeout Loops (3+ consecutive)
  builder/1484740947 — 7 timeouts (10:25–15:45) ⚠️ STUCK
```

## Features

- **Agent overview** — state, last activity, model, session count
- **Session tree** — parent → child relationships (agent → thread → subagent)
- **Error parsing** — timeouts, context overflows, failover errors
- **Timeout loop detection** — catches death spirals (3+ consecutive timeouts)
- **Watch mode** — live dashboard that refreshes
- **JSON output** — pipe to jq, use in scripts
- **Zero dependencies** — Python 3 stdlib only

## Requirements

- Python 3.8+
- OpenClaw deployment with standard directory layout

## License

MIT
