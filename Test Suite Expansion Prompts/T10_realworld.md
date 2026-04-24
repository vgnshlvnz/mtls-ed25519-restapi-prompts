# T10 — Real-World Scenario Integration Tests

## Agent Header
[ACTIVE SKILLS]: SKILL-01 + SKILL-02 + SKILL-04 + SKILL-05
[CURRENT PHASE]: T10 — Real-World Scenario Integration Tests
[GIT BRANCH]: feature/test-t10-realworld

---

## Context
All previous tests hit the server directly. Real deployments sit behind
reverse proxies, serve multiple clients simultaneously, deal with flaky
networks, and are consumed by SDK clients with different cert handling.

## Scenario 1 — Reverse Proxy Pass-Through (3 tests)
Use a Python SSL proxy fixture (no Docker required) that accepts mTLS
connections, extracts client cert, and forwards to FastAPI server.

RW1. Client -> proxy -> server: HTTP 200, response identical to direct connection
RW2. Client cert rejected by proxy: TLS error at proxy, server sees nothing
     (no zombie connections to backend)
RW3. Proxy injects X-Client-CN: "client-01" header
     Server MUST ignore this header and use actual TLS cert CN for allowlist
     (prove server does NOT trust injected headers — critical security check)

## Scenario 2 — Network Degradation (4 tests)
Use socket-level timeout injection (no tc/root required).

ND1. 200ms artificial latency: server handles correctly, response still correct
ND2. 10% packet loss simulation (random sleep in socket wrapper):
     success rate > 90% across multiple requests
ND3. Connection interrupted mid-handshake (TCP connect, ClientHello, then drop):
     server logs one tls_handshake_failed, recovers to accept next connection
ND4. Mid-request disconnect (50% body sent then dropped):
     server logs warning, returns 4xx or graceful handle, does NOT crash

## Scenario 3 — Multi-Tenant Cert Topology (5 tests)
MT1. 3 different valid clients simultaneously: each gets independent response
     with distinct X-Request-IDs, all 3 CNs appear in logs
MT2. Same cert from 2 simultaneous connections: both succeed (cert is stateless)
MT3. Client cycling through 5 certs rapidly: server always uses cert presented
     IN THAT connection (no cached previous cert)
MT4. 10 clients, only 3 CNs in allowlist, all fire simultaneously:
     exactly 3 return 200, exactly 7 return 403, no deadlock
MT5. Renewed cert (new serial, same CN=client-01):
     old cert REJECTED (revoked), new cert 200 — end-to-end revoke+renew lifecycle

## Scenario 4 — SDK Client Patterns (4 tests)
SDK1. requests Session with cert from env vars (MTLS_CERT, MTLS_KEY, MTLS_CA):
      HTTP 200 — documents 12-factor app client pattern
SDK2. httpx Client via explicit SSLContext (not deprecated cert= kwargs):
      HTTP 200, TLS 1.3 negotiated
SDK3. aiohttp AsyncSession with ssl.SSLContext:
      HTTP 200 — proves server works with third HTTP client library
SDK4. urllib3 PoolManager with client cert (direct, not via requests):
      HTTP 200 — urllib3 has slightly different cert handling

## Scenario 5 — Compliance and Audit Scenarios (3 tests)
CA1. Audit completeness: 50 requests across 3 clients, log has exactly 50 entries
     with correct CNs (no dropped entries, no duplicates)
CA2. Request tracing: single POST /data — X-Request-ID appears in response header,
     server log, AND echoed_at response field (full trace ID propagation)
CA3. Cert metadata in logs: every request log line includes cert_serial_number,
     cert_not_after, client_cn (required for compliant audit trail)

## Deliverables
- tests/test_realworld_scenarios.py (>= 20 tests, all @pytest.mark.e2e)
- tests/fixtures/proxy_fixture.py (Python mTLS proxy, no Docker)
- tests/fixtures/network_degradation.py (socket wrapper)
- docs/deployment_guide.md (nginx, Caddy, HAProxy mTLS pass-through examples)
- docs/sdk_integration_guide.md (code examples for each SDK pattern)

## Constraints
- No Docker required — pure Python fixtures
- ND2 packet loss at Python socket layer, NOT tc (requires root)
- requirements-dev.txt: add aiohttp, urllib3
- All e2e tests must be idempotent (safe to run multiple times)
- CA3 requires server to log cert serial and expiry — add to server.py if missing
  (document as a prerequisite server change before writing the test)
