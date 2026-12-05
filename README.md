<p align="center">
  <img src="./assets/header.svg" alt="naura-lab — Python Backend, AI Workflows & n8n Engineering" width="100%" />
</p>

Software engineering lab building reliable automation systems, async Python services, and deterministic AI workflows with strict operational boundaries and offline test verification.

---

### Core Focus

```text
[ AI Agentic Workflows ]         Provider-agnostic LLM adapters, structured JSON routing, stateful Telegram bots
[ Python Backend & Automation ]  Async I/O (asyncio, httpx, FastAPI), SQLite WAL persistence, standalone Windows .exe CLIs
[ n8n Integrations ]             Idempotent webhook pipelines, HMAC-SHA256 signing sidecars, watch-only Web3 monitors
[ Automated QA / Testing ]       100% offline deterministic pytest suites, MockTransport HTTP harnesses, secret guards
```

---

### Flagship Repositories

| Repository | Architecture & Scope | Stack |
| :--- | :--- | :--- |
| [**telegram-ai-ops-bot**](https://github.com/naura-lab/telegram-ai-ops-bot) | Async Telegram operations assistant with an OpenAI-compatible LLM client, sliding-window per-user rate limiter, SQLite WAL conversation/audit store, and admin-gated `/status` telemetry. | `Python 3.11+` `python-telegram-bot v21+` `httpx` `sqlite3` `pytest` |
| [**n8n-ai-automation-kit**](https://github.com/naura-lab/n8n-ai-automation-kit) | Three importable n8n workflow templates (AI lead qualifier, Telegram support router, watch-only Polygon USDC/USDT monitor) paired with a FastAPI validation, SQLite deduplication, and HMAC webhook signing service. | `n8n` `FastAPI` `Pydantic v2` `SQLite` `pytest` |
| [**pulse-web-monitor**](https://github.com/naura-lab/pulse-web-monitor) | Concurrent JSON and RSS/Atom feed monitor that diffs item hashes against local SQLite state, exports formula-safe CSV and dark HTML dashboard reports, and packages cleanly into a standalone Windows `.exe`. | `Python 3.11+` `asyncio` `httpx` `PyInstaller` `pytest` |

---

### Engineering Standards

- **Deterministic Verification:** External APIs, RPC nodes, and messaging layers are isolated behind narrow interfaces and tested offline with `httpx.MockTransport` and protocol fakes.
- **Fault Isolation:** Explicit request timeouts, bounded retry backoff, idempotent deduplication keys, and non-custodial watch-only on-chain monitoring.
- **Strict Secret Hygiene:** Credentials load exclusively from environment variables with `.env` Git-index scanning prior to every push.

---

<sub>Open for fixed-price automation, AI bot, and Python tooling projects — reach out via GitHub discussions/issues or your project brief link.</sub>
