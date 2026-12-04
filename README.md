# guarded-agent-template

[![CI & Evals](https://github.com/moutaz121493/guarded-agent-template/actions/workflows/ci.yml/badge.svg)](https://github.com/moutaz121493/guarded-agent-template/actions/workflows/ci.yml)
[![ARM64 Ready](https://img.shields.io/badge/ARM64-Raspberry_Pi_5-45e08f?style=flat-square)](https://www.raspberrypi.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-4fd1ff?style=flat-square)](LICENSE)

An LLM agent service you can leave running unattended. It has hard step and cost limits, and it **cannot change
anything without a human typing an approval code**. Prompt injection is screened before any token is spent, and
every push runs an eval set in CI.

It comes from automotive test work: a system you can't bound and measure isn't finished.

### Measured in production

It runs 24/7 on the author's Raspberry Pi 5 (4 GB). These are its own numbers from `GET /v1/stats?days=30`
(Groq free tier, 26 Nov – 4 Dec 2026):

| Metric | Value |
| :--- | :--- |
| Runs | 51 (37 completed, 5 paused for approval, 7 ignored without the admin keyword, 2 injection attempts blocked) |
| End-to-end latency | p50 **0.91 s** · p95 **2.38 s** |
| Planner latency | p50 0.46 s · p95 0.83 s |
| Memory | **39 MB** used of a 128 MB container limit |
| LLM cost | **$0.00** (budget ledger enforced; free tier) |
| CI evals | 12/12 EN/DE/AR cases; the build fails below 100 % |

Works on its own, or behind [`whatsapp-agent-kit`](https://github.com/moutaz121493/whatsapp-agent-kit) and
[`pi-n8n-ai-stack`](https://github.com/moutaz121493/pi-n8n-ai-stack).

## Architecture

```mermaid
flowchart LR
    REQ["HTTP / n8n / WhatsApp"] --> INJ["Prompt-Injection Screen"]
    INJ --> BUD["Atomic SQLite Budget Reserve"]
    BUD --> PLAN["Bounded Planner (max_steps / max_cost)"]
    PLAN -->|"Read-only tool"| EXEC["Execute & Synthesize"]
    PLAN -->|"Mutating tool"| HITL["Pause + Approval Code (YES XXXX)"]
    EXEC --> SETTLE["Settle Spend + JSON Trace"]
    HITL --> SETTLE
```

## Quickstart

```bash
git clone https://github.com/moutaz121493/guarded-agent-template.git
cd guarded-agent-template
cp .env.example .env
docker compose up -d --build
```

Test it immediately (zero API cost in default `mock` mode):

```bash
# 1. Health & remaining budget
curl -s http://127.0.0.1:8081/healthz | jq

# 2. Safe read-only tool call
curl -s -X POST http://127.0.0.1:8081/v1/run \
  -H "Content-Type: application/json" \
  -d '{"task": "Check homelab container health status"}' | jq

# 3. Mutating action -> pauses for Human-in-the-Loop approval
curl -s -X POST http://127.0.0.1:8081/v1/run \
  -H "Content-Type: application/json" \
  -d '{"task": "Restart worker-queue container"}' | jq
```

## Running it for real

Production configuration on the Pi:

- `AGENT_PROVIDER=groq` (OpenAI-compatible, Groq free tier, `openai/gpt-oss-20b`), `LLM_ANSWER=1` for answers in English, German or Arabic.
- `HEALTH_SNAPSHOT_DIR` points at a **read-only** mount of the Uptime Kuma status export, so health answers use real monitors. The agent has no Docker socket.
- `RESTART_MODE=dry-run`: the approval flow is real, the restart is not.
- `KB_PATH`: a small JSON file of real (public) homelab facts instead of the sample documents.
- Container: `read_only`, `cap_drop: ALL`, `no-new-privileges`, 128 MB / 0.5 CPU limits.

`GET /v1/stats?days=30` returns the measured numbers from the SQLite run log (no task text is stored):
runs per status, p50/p95 end-to-end and planner latency, and total cost. If the provider fails (network, quota,
invalid JSON), the run degrades to the offline planner instead of erroring, and `last_planner_error` says why.

## Real checks and fixes (optional)

Set `MAINT_URL` to an allowlisted maintenance API (`GET /api/status`, `POST /api/run {action,target}`, `GET /api/job?id=`;
contract in `app/maint.py`) and the agent gains `check_errors`, `fix`, `upgrade`, `job_status` and a real `restart_service`.
The agent itself still has no shell, Docker or root access.

- **Admin keyword**: with `ADMIN_KEYWORD=admin`, every system tool on chat channels (`ADMIN_CHANNELS`, default
  `whatsapp,telegram`) needs that whole word in the message; without it the run is `ignored` and nothing is sent back.
- **Exact targets before approval**: loose names ("the paperless thing", "status refresh job") are matched to the real
  service, container, job or stack first; ambiguous names get "Which one? …" instead of a guess.
- **Approval**: every change asks `<what exactly>? Reply YES <code> within 10 min`; codes expire.
- **Chat can never**: reboot, delete or run free-form commands (`CHAT_ACTIONS` allowlist).

## Personal to-do list (optional)

`TODO_URL` (+ `TODO_ORIGIN` if the backend checks Origin) adds `todo_add`, `todo_list` and `todo_done`:
"todo buy a new cable", "what's on my to-do list?", "todo done 87". These are personal data, not system actions,
so they don't need the admin keyword or an approval code. Backend contract: `GET list`, `POST add {text, prio?}`,
`POST update {id, status}`.

## Automated Evaluation Harness

Every push runs `python3 evals/run_evals.py --provider mock` against `evals/dataset.jsonl` (12 multilingual EN/DE/AR cases covering read-only retrieval, HITL mutating actions, and prompt-injection blocks) and fails CI if pass rate drops below 100%.

## Engineering Guardrails

- **Atomic budget ledger (`app/budget.py`):** Reserves `max_cost_usd` before invoking any LLM and reconciles actual cost after, preventing race-condition overspend.
- **Deterministic HITL boundary (`app/tools.py`):** Every tool declares `mutating: bool`. Mutating tools *cannot* execute until `/v1/approve` receives the short-lived approval code.
- **Zero-cost injection screen (`app/agent.py`):** Blocks common English, German, and Arabic prompt-injection patterns before spending a single token.
- **Non-root minimal container:** Runs as UID `10001` with a `128m` memory limit.

See [SECURITY.md](SECURITY.md) for the threat model.
