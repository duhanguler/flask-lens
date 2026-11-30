# flask-lens

[![CI](https://github.com/duhanguler/flask-lens/actions/workflows/ci.yml/badge.svg)](https://github.com/duhanguler/flask-lens/actions/workflows/ci.yml)
[![PyPI](https://img.shields.io/pypi/v/flask-lens?style=flat-square&color=18181b&logo=pypi&logoColor=white)](https://pypi.org/project/flask-lens/)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-18181b?style=flat-square&logo=python&logoColor=white)](https://www.python.org/downloads/)
[![Typed](https://img.shields.io/badge/Typing-PEP%20561-18181b?style=flat-square)](https://github.com/duhanguler/flask-lens/blob/main/src/flask_lens/py.typed)
[![License: MIT](https://img.shields.io/badge/License-MIT-18181b?style=flat-square)](https://github.com/duhanguler/flask-lens/blob/main/LICENSE)

Request profiler, SQL/N+1 inspector, `EXPLAIN` analyzer, `cProfile` flamegraph, request replayer, and pytest query-count assertions for Flask. Mount `Lens(app, db=db)` to inspect JSON APIs, HTMX endpoints, webhooks, and HTML views at `/__lens` with no external services.

![flask-lens overview and N+1 detection](https://raw.githubusercontent.com/duhanguler/flask-lens/main/docs/assets/overview-n1.png)

## What it does

- **Works beyond HTML responses.** Unlike `Flask-DebugToolbar` (which injects a sidebar only into `text/html`), `flask-lens` stores request history in SQLite WAL or memory and streams updates via SSE for JSON APIs, SPAs, redirects, HTMX, and webhooks.
- **SQL/N+1 detection and `EXPLAIN`.** Normalizes SQLAlchemy queries into fingerprints, flags N+1, duplicate, and slow queries with exact `file:line` callsites, and runs read-only `EXPLAIN` / `EXPLAIN QUERY PLAN` to surface full table scans and temporary sorts.
- **Per-request `cProfile` SVG flamegraph.** Zoomable SVG flamegraph and function table color-coded by layer (User Code, Framework, Third-Party, Stdlib), triggered by `profile_mode` (`"always"`, `"slow"`, `"on_demand"`, `"off"`), `@lens.profile`, or the `X-Lens-Profile: 1` header.
- **Request replay, diff, and exception capture.** Edit headers, query params, or JSON bodies inside `/__lens`, replay against your Flask app, and compare latency, query count, and SQL fingerprints side by side. Captures unhandled exceptions with redacted local variables and headers.
- **Pytest query guardrails.** Built-in `assert_num_queries`, `assert_max_queries`, `assert_no_n_plus_one`, and auto-registered `pytest11` markers catch N+1 regressions in CI.

## Quickstart

### 1. Install

```bash
pip install flask-lens
# With Flask-SQLAlchemy extra:
pip install "flask-lens[flask-sqlalchemy]"
```

Depends only on `flask` and `werkzeug`. SQLAlchemy, `requests`, `urllib3`, and `httpx` instrumentation activates automatically when those packages are installed.

### 2. Mount on your app

```python
from flask import Flask
from flask_sqlalchemy import SQLAlchemy
from flask_lens import Lens

app = Flask(__name__)
app.config["SQLALCHEMY_DATABASE_URI"] = "sqlite:///app.db"

db = SQLAlchemy(app)
lens = Lens(app, db=db)  # Console at http://127.0.0.1:5000/__lens
```

Application factory pattern:

```python
db = SQLAlchemy()
lens = Lens()

def create_app() -> Flask:
    app = Flask(__name__)
    app.config["SQLALCHEMY_DATABASE_URI"] = "sqlite:///app.db"
    db.init_app(app)
    lens.init_app(app, db=db)
    return app
```

### 3. Try the bookstore demo

```bash
git clone https://github.com/duhanguler/flask-lens.git
cd flask-lens
uv venv && uv pip install -e ".[dev]"
python examples/bookstore_app.py
# Open http://127.0.0.1:5050/ and http://127.0.0.1:5050/__lens
```

## Views

<table>
  <tr>
    <td width="50%">
      <strong>SQL Inspector &amp; EXPLAIN</strong>
      <img src="https://raw.githubusercontent.com/duhanguler/flask-lens/main/docs/assets/sql-explain.png" alt="SQL inspector and EXPLAIN output" width="100%" />
    </td>
    <td width="50%">
      <strong>cProfile SVG Flamegraph</strong>
      <img src="https://raw.githubusercontent.com/duhanguler/flask-lens/main/docs/assets/flamegraph.png" alt="cProfile SVG flamegraph" width="100%" />
    </td>
  </tr>
  <tr>
    <td width="50%">
      <strong>Request Replay &amp; Diff</strong>
      <img src="https://raw.githubusercontent.com/duhanguler/flask-lens/main/docs/assets/compare-diff.png" alt="Before and after request comparison" width="100%" />
    </td>
    <td width="50%">
      <strong>Exception Inspector &amp; Redaction</strong>
      <img src="https://raw.githubusercontent.com/duhanguler/flask-lens/main/docs/assets/exception-inspector.png" alt="Exception traceback with redacted locals" width="100%" />
    </td>
  </tr>
</table>

## Pytest Guardrails

```python
import pytest
from flask_lens import assert_max_queries, assert_no_n_plus_one, assert_num_queries


def test_authors_endpoint(client, db):
    with assert_num_queries(db, 2):
        resp = client.get("/api/authors?optimized=1")
        assert resp.status_code == 200

    with assert_no_n_plus_one(db, threshold=3):
        client.get("/api/authors?optimized=1")


@pytest.mark.max_queries(2)
@pytest.mark.no_n_plus_one
def test_authors_declarative(client, db):
    assert client.get("/api/authors?optimized=1").status_code == 200
```

See [docs/testing-guardrails.md](https://github.com/duhanguler/flask-lens/blob/main/docs/testing-guardrails.md) for fixture options and failure reports.

## Spans, CLI & Architecture

<details>
<summary><strong>Custom Spans, Server-Timing &amp; Flask CLI</strong></summary>

```python
@app.post("/api/orders")
@lens.profile
def create_order():
    with lens.span("payment.authorize", provider="stripe") as meta:
        charge = authorize_payment()
        meta["charge_id"] = charge.id

    lens.event("order.created", {"amount_cents": 4900})
    return jsonify({"ok": True}), 201
```

Each captured response includes W3C `Server-Timing` and `X-Lens-Request-Id` headers for Chrome DevTools:

```http
Server-Timing: total;dur=10.90, sql;dur=0.12;desc="13 queries"
X-Lens-Request-Id: 24e3ed17d96c4a58
```

Built-in `flask lens` CLI commands:

```bash
flask lens status                     # Active config, watched engines, stored counts
flask lens stats --limit 15           # Per-endpoint p50/p95/p99 latency, SQL & N+1 counts
flask lens slow --limit 10            # Top normalized SQL fingerprints by total time
flask lens export report.json         # Export telemetry snapshot
flask lens clear                      # Clear stored telemetry
```

</details>

<details>
<summary><strong>Architecture Diagram</strong></summary>

```mermaid
flowchart LR
    Req["Flask Request"] --> Hooks["Lens Lifecycle Hooks"]
    Hooks --> Ctx["ContextVar RequestContext"]
    SQLA["SQLAlchemy Events"] --> Ctx
    HTTP["urllib3 / httpx Wrappers"] --> Ctx
    Logs["LogHandler"] --> Ctx
    Prof["cProfile"] --> Ctx
    Ctx --> Analyzer["SQL Normalizer, N+1 & Redactor"]
    Analyzer --> Store["SQLite WAL / Memory Ring-Buffer"]
    Analyzer --> SSE["SSE Broadcaster"]
    Store & SSE --> BP["/__lens Blueprint"]
```

</details>

## Benchmarks

CPython 3.13, macOS Apple Silicon, 300 iterations after 30 warmups via [benchmarks/bench_overhead.py](https://github.com/duhanguler/flask-lens/blob/main/benchmarks/bench_overhead.py) (`make bench`):

| Scenario | JSON `/ping` Mean | JSON Delta | SQLAlchemy `/items` Mean | SQLAlchemy Delta |
| :--- | ---: | ---: | ---: | ---: |
| Plain Flask (baseline) | `0.090 ms` | baseline | `0.202 ms` | baseline |
| `Lens(enabled=False)` | `0.084 ms` | `~0.000 ms` | `0.200 ms` | `~0.000 ms` |
| `Lens(storage="memory", profile_mode="off")` | `0.147 ms` | `+0.057 ms` | `0.375 ms` | `+0.172 ms` |
| `Lens(storage="sqlite", profile_mode="off")` | `0.249 ms` | `+0.159 ms` | `0.604 ms` | `+0.401 ms` |
| `Lens(storage="sqlite", profile_mode="always")` | `1.302 ms` | `+1.212 ms` | `6.339 ms` | `+6.137 ms` |

Use `profile_mode="on_demand"` or `profile_mode="slow"` on busy staging instances to keep overhead under `0.4 ms`.

## Limitations

- **Dev and staging focus.** Intended for local debugging and gated staging (`authorize=lambda req: ...`), not as a distributed APM replacement for production fleets.
- **Single-node storage.** Telemetry is kept in memory or a local SQLite WAL ring-buffer rather than a shared multi-host collector.
- **`cProfile` cost.** Always-on `cProfile` adds ~1-6 ms per request; leave `profile_mode` on `"on_demand"` or `"slow"` outside targeted profiling.

## Security & Development

- **Access control & safety:** Gate `/__lens` outside localhost with `authorize=...`. Sensitive headers, JSON/form fields, SQL bind values, and exception locals are redacted to `[REDACTED]` before storage. `EXPLAIN` rejects non-`SELECT` and multi-statement queries; replay rejects external URLs and `/__lens` paths.
- Configuration: [docs/configuration.md](https://github.com/duhanguler/flask-lens/blob/main/docs/configuration.md) · Security: [SECURITY.md](https://github.com/duhanguler/flask-lens/blob/main/SECURITY.md)

```bash
make install   # Create .venv via uv and install dev dependencies
make check     # ruff lint/format + mypy --strict + pytest coverage
make bench     # Run WSGI overhead benchmarks
make build     # Build wheel & sdist via hatchling
```

## License

[MIT](https://github.com/duhanguler/flask-lens/blob/main/LICENSE)
