# Resilient API Monitor

An asynchronous Python endpoint monitor with bounded retries, explicit timeouts, SQLite history, and a command-line interface. This is a local engineering demonstration, not a continuously running production alerting service.

## Features
- Concurrent HTTP/HTTPS endpoint checks.
- Explicit request timeouts and bounded exponential backoff for transient failures.
- Retries HTTP 429 and selected 5xx responses; reports other responses without retrying.
- SQLite check history and recent availability summaries.
- JSON configuration and command-line overrides.
- Local-server tests that do not require public internet access.

## Requirements
- Python 3.11+
- No runtime third-party dependencies.

## Quick start
```bash
git clone https://github.com/Charan-polineni/resilient-api-monitor.git
cd resilient-api-monitor
python -m venv .venv
```

Activate the environment:
```bash
# macOS / Linux
source .venv/bin/activate

# Windows PowerShell
.venv\\Scripts\\Activate.ps1
```

Run the example endpoints:
```bash
python -m api_monitor
```

Or specify endpoints directly:
```bash
python -m api_monitor --url https://example.com --url https://www.python.org
```

Use a config file, custom timeout, and database:
```bash
python -m api_monitor --config config.example.json --timeout 3 --db checks.sqlite3
python -m api_monitor --history 10 --db checks.sqlite3
```

Exit status is 1 if any endpoint is unhealthy and 2 for invalid configuration or command-line input.

## Configuration
Copy `config.example.json` to `config.json` and edit the targets. Local `config.json` and SQLite database files are ignored by Git.

## Project structure
```text
api_monitor/
  __init__.py
  __main__.py
  checker.py
  config.py
  database.py
  models.py
tests/
  test_checker.py
  test_config.py
  test_database.py
.github/workflows/tests.yml
config.example.json
pyproject.toml
```

## Tests
```bash
python -m pip install -e .
python -m unittest discover -s tests -v
```

GitHub Actions runs the suite on Python 3.11 and 3.12 for pushes and pull requests.

## Design boundaries
- Retry delays are bounded.
- Tests use a local fake HTTP server and temporary databases.
- SQLite is local persistence, not a distributed monitoring store.
- No continuous scheduling, alert delivery, authentication, dashboard, or production-grade secret management is implemented.
- Only test endpoints you are authorized to access; do not commit credentials or private endpoint details.

## License
MIT. See [LICENSE](LICENSE).

## Design decisions

Use bounded retries and explicit timeouts to keep individual checks from waiting indefinitely. SQLite provides simple local history without a separate database service.

A single CLI run does not provide scheduling or alert delivery. For production, add a scheduler, authenticated alert integration, service metrics and a circuit breaker with tested recovery behavior.
