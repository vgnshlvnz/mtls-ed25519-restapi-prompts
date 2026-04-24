# T5 — Certificate Lifecycle & PKI Edge Case Tests

## Agent Header
[ACTIVE SKILLS]: SKILL-01 (PKI Engineer) + SKILL-05 (Hardening & Automation Engineer)
[CURRENT PHASE]: T5 — Certificate Lifecycle & PKI Edge Case Tests
[GIT BRANCH]: feature/test-t5-pki-lifecycle

---

## Context
Wiki gaps: server cert rotation (partial), CA key rotation (not tested),
CRL expiry time bomb (ultrareview bug004), fail-open on missing CRL (bug002).

## Group A — CRL Edge Cases (6 tests)
CR1. CRL expired (nextUpdate in the past): server MUST reject ALL connections
     Reproduce ultrareview bug004 — this was a time bomb
CR2. CRL missing file: server MUST raise FileNotFoundError at startup
     NOT silently fail open (was bug002 in ultrareview)
CR3. CRL for wrong CA: server must reject at startup or first use
CR4. Empty CRL (no revoked certs): server MUST accept valid clients (regression)
CR5. CRL with 1000 revoked serials: unrevoked valid client admitted in < 100ms
CR6. CRL regeneration mid-flight: revoke cert, regenerate CRL while server runs,
     verify revoked cert is rejected on next connection

## Group B — Certificate Expiry (4 tests)
EX1. Client cert expires during test: connect immediately (200), wait 4s,
     connect again (TLS failure). Proves expiry checked at connection time.
EX2. Server cert expiring in 2 days: assert WARNING log at startup
EX3. CA cert already expired: server MUST refuse to start
EX4. Clock skew: cert with notBefore = now + 1 hour: server MUST reject

## Group C — Server Cert Rotation (4 tests)
SR1. Hot rotation: replace server.crt/key on disk, SIGHUP to reload.
     New connections use new cert; in-flight requests complete.
SR2. New server cert, same CA, old client cert: assert 200
SR3. Server cert signed by second trusted CA (multi-CA bundle): assert 200
SR4. Concurrent rotation: 10 connections during cert file replacement.
     Assert no connection sees a torn/partial cert file.

## Group D — CA Key Rotation (3 tests)
CA1. Full CA rotation: old client cert REJECTED, new client cert ACCEPTED
CA2. Cross-signing period (both CAs trusted): old cert 200, new cert 200, untrusted REJECT
CA3. CA key compromise (removed from trust bundle): ALL previously-valid certs REJECTED

## Group E — Allowlist Management (3 tests)
AL1. Add new CN at runtime: before=403, after reload=200
AL2. Remove CN at runtime: before=200, after=403
AL3. Allowlist with 1000 CNs: lookup time < 1ms regardless of size
     (catch accidental list scan vs set lookup — O(1) required)

## Deliverables
- tests/test_pki_lifecycle.py (>= 20 tests)
- tests/fixtures/pki_factory.py (programmatic cert generation helper)
- tests/conftest.py updated with pki_factory
- docs/pki_rotation_runbook.md

## Constraints
- EX1: use openssl -startdate/-enddate with explicit timestamps, NOT -days
- SR4: use os.replace() (atomic), assert no test sees zero-byte cert file
- All generated certs in tempfile.mkdtemp() — NEVER in pki/
- CA3 is destructive — run last, restore state in fixture finalizer
