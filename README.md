<p align="center">
  <img src="./assets/header.svg" alt="naura-lab — Python Systems & Agentic Automation" width="100%" />
</p>

Independent software engineering lab focused on **typed Python systems**, **deterministic AI agent workflows**, and **resilient automation pipelines**. Every component is designed around explicit contracts, bounded failure modes, and offline-verifiable test suites.

---

### Core Focus

```text
[ Python Engineering ]      Async I/O (asyncio, httpx), strict data modeling, modular CLI & service design
[ AI Agentic Workflows ]    Bounded tool-calling loops, provider-agnostic adapters, stateful chat routing
[ Automation Pipelines ]    Concurrent telemetry & endpoint probing, structured CSV/HTML/JSON reporting
[ Security & Verification ] Secret-hygiene scanning, input sanitization, 100% offline pytest suites
```

---

### Public Reference Repositories

| Repository | Architecture & Scope | Stack |
| :--- | :--- | :--- |
| [**ai-agent-telegram-starter**](https://github.com/naura-lab/ai-agent-telegram-starter) | Modular async Telegram bot & tool-calling agent boilerplate with pluggable handlers, per-user rate limiting, bounded execution steps, and offline test coverage. | `Python 3.11+` `python-telegram-bot v21+` `httpx` `pytest` |
| [**web-monitor-export-cli**](https://github.com/naura-lab/web-monitor-export-cli) | Concurrent HTTP/HTTPS endpoint probe CLI with retry/latency telemetry (`p50`/`p95`), CSV formula-safe export, and self-contained dark HTML reports. | `Python 3.11+` `asyncio` `httpx` `pytest` |

---

### Engineering Standards

- **Deterministic Testing:** External HTTP APIs, LLM endpoints, and messaging transports are isolated behind narrow interfaces and verified offline using `httpx.MockTransport` and protocol fakes.
- **Operational Safety:** Strict timeouts, bounded retry budgets, semaphore-controlled concurrency, and explicit exit codes on every CLI and background worker.
- **Zero-Trust Configuration:** Secrets load exclusively from environment boundaries with startup validation, `.env` Git-index guards, and sanitized report outputs.
