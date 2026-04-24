# Test Suite Expansion — Master Index
## mTLS ED25519 API — Extended Test Suite (10 Phases)

Source wiki: https://github.com/vgnshlvnz/mtls-ed25519-api/wiki
Current baseline: 22 test points across 5 layers (as of v1.0.0)
Target after all phases: ~175+ automated test points

---

## Execution Order

| Phase | File | New Tests | Primary Gap Closed |
|-------|------|-----------|-------------------|
| T1 | T1_pytest_coverage.md | ~24 | pytest migration, coverage baseline, fixtures |
| T2 | T2_tls_attacks.md | ~17 | TLS downgrade, cipher, chain, handshake attacks |
| T3 | T3_contract_fuzzing.md | ~26 | API contracts, hypothesis fuzzing, header injection |
| T4 | T4_load_performance.md | ~11 | Locust load, 100-client concurrency, stability |
| T5 | T5_pki_lifecycle.md | ~20 | CRL expiry, server/CA rotation, allowlist edge cases |
| T6 | T6_pentest.md | ~22 | CN injection, bypass, info disclosure, log injection |
| T7 | T7_observability.md | ~20 | Structured logs, health semantics, graceful shutdown |
| T8 | T8_github_actions.md | 0 new tests | CI pipeline with 8 jobs, gating, badges |
| T9 | T9_mutation.md | ~15 | Mutation score >=80%, dead code analysis |
| T10 | T10_realworld.md | ~20 | Proxy, network degradation, multi-tenant, SDKs |

---

## How to Use Each Prompt

1. Open AGENT_SKILLS.md from the parent folder and paste as system context
2. Open the phase prompt file
3. Use this invocation header:

[AGENT SKILL LOAD]: mtls-ed25519-api
[ACTIVE SKILLS]: see phase file header
[CURRENT PHASE]: see phase file header
[GIT BRANCH]: see phase file header
[TASK]: Execute the following phase prompt in full.
        Produce all deliverables listed.
        Commit each logical unit separately.
        Do not proceed to next phase without explicit instruction.

--- BEGIN PHASE PROMPT ---
<paste phase file content here>
--- END PHASE PROMPT ---

---

## Dependencies Between Phases

- T1 must run first: creates conftest.py, fixtures, coverage infra used by all phases
- T2, T3, T4 can run in parallel after T1
- T5 depends on T1 (uses pki_factory fixture)
- T6 depends on T5 (uses cert generation from pki_factory)
- T7 is independent after T1
- T8 depends on T1-T7 being complete (wraps everything in CI)
- T9 depends on T1-T7 (needs full test suite to run mutation against)
- T10 depends on T1, T5, T7 (uses server fixture, PKI, and log assertions)

---

## Wiki Gaps Addressed

From the "What is NOT tested" section of the project wiki:

| Wiki Gap | Phase That Closes It |
|----------|---------------------|
| Performance / load testing | T4 |
| Long-running stability | T4 (ST1) |
| CI / GitHub Actions | T8 |
| Fuzzing the HTTP layer | T3 |
| Cross-platform (macOS) | T10 (SDK tests) |
| Parallel-client scaling | T4 (CS1-CS5) |
| Server-cert rotation | T5 (SR1-SR4) |
| Out-of-band CA key rotation | T5 (CA1-CA3) |
| Ultrareview bug004 (CRL expiry time bomb) | T5 (CR1) |
| Ultrareview bug002 (fail-open on missing CRL) | T5 (CR2) |
| Ultrareview bug020 (cert pin format parsing) | T6 (PP1-PP3) |
