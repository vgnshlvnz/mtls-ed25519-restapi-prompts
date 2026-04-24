# T4 — Load, Concurrency & Performance Regression Tests

## Agent Header
[ACTIVE SKILLS]: SKILL-04 (Test Engineer) + SKILL-02 (Python API Developer)
[CURRENT PHASE]: T4 — Load, Concurrency & Performance Regression Tests
[GIT BRANCH]: feature/test-t4-load-performance

---

## Context
Wiki gap: "performance / load testing — not done" and
"parallel-client scaling — light (3 concurrent)."

## Part 1 — pytest-benchmark Baselines (tests/test_performance.py)
All @pytest.mark.performance, 100 rounds, 5 warmup.

PB1. Single mTLS handshake + GET /health round trip: median < 50ms
PB2. GET /data response time (session reuse, no handshake): median < 10ms
PB3. POST /data with 1KB body: median < 15ms
PB4. extract_cn() called 10,000 times: total < 100ms
PB5. subject_fingerprint() called 10,000 times: total < 100ms

Save to .benchmarks/ (commit JSON). Use --benchmark-compare,
fail CI if median regresses > 20%.

## Part 2 — Locust Load Test (tests/locustfile.py)
class mTLSUser(HttpUser):
- Client cert + CA cert for mTLS
- wait_time = between(0.1, 0.5)
Tasks: health_check (weight=3), get_data (weight=2), post_data (weight=1)

make load-test runs:
  locust -f tests/locustfile.py --headless -u 20 --spawn-rate 5
  --run-time 30s --host https://127.0.0.1:8443 --exit-code-on-error 1

Pass thresholds:
- 0% failure rate
- p95 < 200ms
- p99 < 500ms

## Part 3 — Concurrency Stress Tests (tests/test_concurrency.py)
All @pytest.mark.slow.

CS1. 100 concurrent valid clients (fresh handshake each): all 200, total < 15s
CS2. 50 concurrent requests on single shared session: all 200, total < 5s
CS3. Mixed concurrent: 20 valid + 10 no-cert + 10 wrong-CN simultaneously
     Assert exactly 20=200, 10=ssl.SSLError, 10=403
     (Race condition in middleware would corrupt these counts)
CS4. 200 connections simultaneously — after burst, single request still succeeds < 2s
CS5. Thundering herd: 50 clients synchronised start via asyncio.Barrier,
     all complete within 10s

## Part 4 — Long-Running Stability (tests/test_stability.py)
ST1. 1000 sequential requests over ~60s (60ms sleep between):
     - Zero 5xx responses
     - Zero connection errors
     - Server RSS memory growth < 50MB (via psutil)
     - Response time p99 does not degrade (first 100 vs last 100)

## Deliverables
- tests/test_performance.py (5 benchmarks)
- tests/locustfile.py (mTLS Locust user + 3 tasks)
- tests/test_concurrency.py (5 concurrency tests)
- tests/test_stability.py (1 stability test)
- Makefile: make load-test, make bench, make stress
- requirements-dev.txt: add locust, pytest-benchmark, psutil
- .benchmarks/.gitkeep
- docs/performance_baselines.md

## Constraints
- Benchmark tests NOT in make test-all by default — run via pytest -m performance
- CS3 is critical — do not simplify it
- ST1 uses psutil.Process(server_pid).memory_info().rss (document as approximation)
