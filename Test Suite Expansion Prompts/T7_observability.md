# T7 — Observability & Operational Tests

## Agent Header
[ACTIVE SKILLS]: SKILL-02 (Python API Developer) + SKILL-04 (Test Engineer)
[CURRENT PHASE]: T7 — Observability & Operational Tests
[GIT BRANCH]: feature/test-t7-observability

---

## Context
No current tests verify log format, log completeness, health check semantics
beyond HTTP 200, or graceful shutdown. Operational teams rely on these.

## Part 1 — Structured Logging Tests (8 tests)
Parse the server log file (JSON lines format), assert on content.

L1. Every successful request: one INFO log line with method, path, client_cn,
    status_code, request_id, elapsed_ms
L2. Every 403: one WARNING with client_cn, reason="cn_not_allowlisted", client_ip
L3. Every TLS failure: one WARNING with event="tls_handshake_failed", client_ip
    (no CN — we don't have one at TLS failure time)
L4. Server startup: one INFO with event="server_started", bind_addr,
    tls_version_min, cert_expiry_days
L5. Log format: valid JSON for every line — parse 100 lines, all pass json.loads()
L6. request_id in log matches X-Request-ID in response header
L7. No log line contains "PRIVATE KEY" or "BEGIN CERTIFICATE" — key material never logged
L8. Concurrent requests produce non-interleaved log lines (20 concurrent,
    assert each line is valid JSON — no two objects merged on one line)

## Part 2 — Health Check Semantics (5 tests)
H1. GET /health returns 200 when healthy
H2. Response includes uptime_seconds
H3. Response includes cert_expires_in_days > 0
H4. Response includes crl_age_seconds < 3600 (CRL loaded within the hour)
H5. Simulated CRL expiry (from T5/CR1): GET /health returns 503 or connections fail

## Part 3 — Graceful Shutdown Tests (4 tests)
GS1. SIGTERM: finishes all in-flight requests before exiting, exit code 0
     (use a slow 500ms handler route gated by TEST_MODE env var)
GS2. SIGINT: clean exit code 0, log line: event="server_shutdown", reason="SIGINT"
GS3. SIGKILL then restart: second start does not fail with "address already in use"
GS4. Rapid restart (start, wait 100ms, kill, restart immediately): no port collision
     (SO_REUSEADDR must be set — common omission)

## Part 4 — Operational Configuration Tests (3 tests)
OC1. Missing CA cert path: clean error message, non-zero exit, not a traceback
OC2. Invalid PEM file as CA cert: clean error, not traceback
OC3. Port already in use: clean "port 8443 is already in use", not raw OSError

## Deliverables
- tests/test_observability.py (>= 20 tests, @pytest.mark.integration)
- server/logging_config.py (JSON structured logging config module)
- docs/log_schema.md (every log event name, level, fields)
- Makefile: make test-observability

## Constraints
- Log tests require server to write to a temp log file
  Use fixture starting server with --log-file=/tmp/test.log
- L8: use threading.Barrier to synchronise 20 threads
- GS1: add /slow route gated by TEST_MODE env var (not in production)
