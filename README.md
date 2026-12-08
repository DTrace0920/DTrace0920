# Hi, I'm DTrace0920 👋

Computer Science undergraduate. I build small, self-hosted systems and then measure them — because "it works" and "it works at 3 a.m. for a month" are different problems.

## What I'm working on

**[qq-agent-observability-dw](https://github.com/DTrace0920/qq-agent-observability-dw)** — a four-layer telemetry warehouse (ODS → DWD → DWS → ADS) on DuckDB for a QQ AI companion agent.
It turns raw agent logs into cost, cache-hit, context-growth, tool-health and self-initiated-behaviour metrics. 280 turns / ¥58.12 / 97% cache hit / 6.2% tool failure rate on a redacted 30-day sample.

```
raw logs → ingest (redact) → ODS → DWD → DWS → ADS → reports/*.csv
```

- One command builds everything: `make all`
- 18 assertions in `tests/test_metrics.py`; GitHub Actions runs them on every push
- Published sample is fully redacted: hashed keys, no message bodies, scrubbed paths

## Things I care about

- **Measure before optimizing.** I keep a token ledger and a tool-call log for my own agent, then let the numbers pick the next task.
- **Boundaries are features.** An agent without a spending limit, a tool allowlist and a rotation policy is a liability, not a product.
- **Small tools, read clearly.** DuckDB over Spark when the data is 30 MB. One SQL file over a framework when one file is enough.

## Selected work

| Repo | What it is | Stack |
|---|---|---|
| [qq-agent-observability-dw](https://github.com/DTrace0920/qq-agent-observability-dw) | Four-layer telemetry warehouse for an AI agent | DuckDB · SQL · Python |
| *(planned)* qq-agent-design | Architecture notes for a long-running personal agent: prompt layering, tool-surface shrink, session rotation | docs-first |

## Toolbox

`Python` · `SQL` · `DuckDB` · `Pandas` · `Git` · `PowerShell` · `Windows Server ops` · `LLM agent engineering (prompting, tool design, evals)`

## Currently learning

Data modelling for small systems · query optimization in DuckDB · writing evals that actually fail when things break.

---

<sub>Most of my work is private by default — it touches personal data. If you want to see something specific, open an issue and ask.</sub>
