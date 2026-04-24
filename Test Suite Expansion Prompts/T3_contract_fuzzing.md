# T3 — API Contract + Fuzzing Tests

## Agent Header
[ACTIVE SKILLS]: SKILL-02 (Python API Developer) + SKILL-04 (Test Engineer)
[CURRENT PHASE]: T3 — API Contract + Fuzzing Tests
[GIT BRANCH]: feature/test-t3-contract-fuzzing

---

## Context
Current tests check HTTP 200 and one response key per endpoint.
They do not verify error shapes, edge-case inputs, oversized payloads,
type coercion, or header contracts.

## Task
Write tests/test_api_contracts.py and tests/test_api_fuzzing.py.

## Part 1 — Contract Tests (tests/test_api_contracts.py)

### GET /health (5 tests)
H1. Schema: exactly keys status, tls, version
H2. status is always string "ok"
H3. tls is always bool True (not string "true")
H4. Content-Type header is application/json
H5. X-Request-ID header present and valid UUID4

### GET /data (4 tests)
D1. readings key exists and is a list
D2. Each reading has sensor_id (str), value (float), unit (str)
D3. generated_at is valid ISO8601 timestamp
D4. Response shape is deterministic across 10 consecutive calls

### POST /data (8 tests)
P1. Valid body: returns 200 with echoed_at
P2. Missing sensor_id: returns 422
P3. Missing value: returns 422
P4. Wrong type for value (string "hot"): returns 422
P5. Extra unexpected key: returns 200 (Pydantic ignores extra fields)
P6. value is integer not float (42 vs 42.0): returns 200 (coercion)
P7. Content-Type: text/plain: returns 422
P8. Empty body {}: returns 422

## Part 2 — Fuzzing Tests (tests/test_api_fuzzing.py, using hypothesis)

F1. @given(st.text()) for sensor_id: assert server always returns 200 or 422, never 500
F2. @given(st.floats(allow_nan=True, allow_infinity=True)) for value:
    NaN and Infinity — document actual behaviour, assert consistency
F3. @given(st.integers(min_value=-2**63, max_value=2**63)) for value: no 500
F4. @given(st.binary(min_size=1, max_size=65536)) as raw POST body: returns 400 or 422, not 500
F5. @given(st.dictionaries(st.text(), st.text(), max_size=100)): no 500
F6. 10MB POST body: returns 413 or 422 within 5 seconds
F7. 100-levels-deep nested JSON: no 500, no RecursionError
F8. Unicode boundary sensor_id values (null bytes, RTL override, SQL injection,
    XSS string): 200 or 422, never 500

## Part 3 — Header Injection Tests (5 tests)
HI1. Host header with null byte: 400 or connection drop
HI2. X-Forwarded-For with injected newlines: 400 or stripped
HI3. Content-Length mismatch (claim 100, send 10): 400
HI4. Transfer-Encoding: chunked with malformed chunk sizes: 400
HI5. Duplicate Content-Type headers: 400 or last-wins, not 500

## Deliverables
- tests/test_api_contracts.py (>= 18 tests, @pytest.mark.integration)
- tests/test_api_fuzzing.py (>= 8 fuzz tests, @pytest.mark.slow)
- hypothesis profile in conftest.py
- requirements-dev.txt: add hypothesis
- docs/api_contract.md (machine-readable API contract spec)

## Constraints
- No test relies on specific generated hypothesis values — assert properties only
- Fuzz tests: @settings(max_examples=100, deadline=60000)
- All contract tests use live server (session-scoped fixture from T1)
