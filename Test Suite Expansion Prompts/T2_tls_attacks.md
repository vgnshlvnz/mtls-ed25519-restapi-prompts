# T2 — TLS Protocol Attack Surface Tests

## Agent Header
[ACTIVE SKILLS]: SKILL-01 (PKI Engineer) + SKILL-03 (Security Enforcement Engineer)
[CURRENT PHASE]: T2 — TLS Protocol Attack Surface Tests
[GIT BRANCH]: feature/test-t2-tls-attacks

---

## Context
Current TLS-layer tests only cover: no client cert, and rogue CA.
Real-world attackers attempt many other TLS-layer attacks.

## Task
Write tests/test_tls_attacks.py and tests/tls_attack_matrix.sh covering
the attacks below. Each test must document: ATTACK, EXPECTED, FAILURE_MEANS.

## Attack Scenarios

### Group A — Protocol downgrade (4 tests)
A1. Force TLS 1.0 (openssl s_client -tls1): server MUST reject
A2. Force TLS 1.1 (openssl s_client -tls1_1): server MUST reject
A3. Force TLS 1.2 (openssl s_client -tls1_2): server MUST accept (our minimum)
A4. Force TLS 1.3 (openssl s_client -tls1_3): server MUST accept (preferred)

### Group B — Cipher suite attacks (3 tests)
B1. NULL cipher (no encryption): server MUST reject
B2. EXPORT-grade cipher (RC4-MD5 if available): server MUST reject
B3. AES-256-GCM-SHA384 explicitly: MUST succeed (sanity check)

### Group C — Certificate chain attacks (5 tests)
C1. Expired client cert: server MUST reject at TLS layer
C2. Client cert with future notBefore (not yet valid): reject
C3. 3-level chain (CA -> intermediate -> client, intermediate not trusted): reject
C4. Client cert with wrong key usage (dataEncipherment, not digitalSignature): reject
C5. Self-signed client cert (no CA at all): reject

### Group D — Handshake manipulation (3 tests)
D1. ClientHello with no SNI: must not crash (server is IP-bound)
D2. 50 concurrent connections, all valid: server handles all, returns 200 each
D3. Slow handshake (send ClientHello then wait 10s): server must timeout cleanly

### Group E — Replay and session attacks (2 tests)
E1. Session resumption attempt from different process: document behaviour
E2. Two certs with same serial number (one valid, one wrong CN): verify
    server does not confuse them (exercises CRL serial-based revocation)

## Implementation Requirements
- Group A and B: subprocess + openssl s_client, assert on return code/stderr
- Group C: Python ssl module or subprocess openssl
- All tests: @pytest.mark.security
- Each test has docstring: ATTACK:, EXPECTED:, FAILURE_MEANS:
- Temp certs cleaned up in fixture finalizer
- Total new test count: >= 17

## Deliverables
- tests/test_tls_attacks.py (Groups A-E, >= 17 tests)
- tests/tls_attack_matrix.sh (shell wrapper, PASS/FAIL table per group)
- tests/conftest.py updated with tls_attack_fixtures
- docs/tls_threat_model.md (one page: each attack, why it matters, server defence)

## Constraints
- Temp certs in tempfile.mkdtemp() — NEVER in pki/
- Group D2: cap at 50 concurrent, 30s timeout
- If openssl version lacks a cipher: pytest.skip() with reason
- All tests: @pytest.mark.security AND @pytest.mark.slow
