# T8 — GitHub Actions CI Pipeline

## Agent Header
[ACTIVE SKILLS]: SKILL-05 (Hardening & Automation Engineer)
[CURRENT PHASE]: T8 — GitHub Actions CI Pipeline
[GIT BRANCH]: feature/test-t8-github-actions

---

## Context
Wiki gap: "CI / GitHub Actions — not set up. make test runs locally only."

## Job 1: lint (no dependencies, every push)
- ubuntu-22.04, Python 3.11
- ruff check, ruff format --check, shellcheck on all .sh files
- pre-commit run --all-files
- timeout-minutes: 10

## Job 2: pki-smoke (depends on lint)
- Runs pki_setup.sh, verifies cert chains, asserts ED25519, asserts .key not tracked
- Caches pki/ with key: pki-${{ hashFiles('scripts/pki_setup.sh') }}
- timeout-minutes: 10

## Job 3: unit-tests (depends on lint, NOT pki-smoke)
- pytest -m unit --cov=server --cov-report=xml
- Upload coverage.xml artifact
- Fail if coverage < 80% (raised from T1 baseline of 70%)
- Use pytest-xdist: -n auto
- Upload JUnit XML artifact
- timeout-minutes: 15

## Job 4: integration-tests (depends on pki-smoke)
- Restore pki/ cache from Job 2
- Start server as background service step
- pytest -m integration --timeout=60
- bash tests/curl_tests.sh
- bash tests/negative_tests.sh
- Matrix: ubuntu-22.04 + ubuntu-20.04
- timeout-minutes: 20

## Job 5: security-tests (depends on integration-tests)
- pytest -m security --timeout=120
- bash tests/tls_attack_matrix.sh
- Zero tolerance: ANY failure blocks the build
- timeout-minutes: 30

## Job 6: coverage-gate (depends on unit-tests + integration-tests)
- Combine coverage artifacts
- Assert total coverage >= 85%
- Post coverage comment to PR
- Upload combined HTML report (retained 30 days)

## Job 7: performance-regression (depends on integration-tests, main only)
- pytest -m performance (pytest-benchmark)
- Compare against stored .benchmarks/ baseline
- Fail if any benchmark regresses > 20%

## Job 8: release-gate (depends on all jobs, tag push v*.*.* only)
- Full: make clean && make pki && make server && make test && make stop
- Run 10 final verification assertions from MASTER_INSTRUCTIONS.md
- On pass: create GitHub Release with test report attached

## Additional Requirements
- Secret scan job: git log for *.key + truffleHog or gitleaks
- Concurrency: cancel-in-progress: true for PRs, unlimited on main
- All jobs: timeout-minutes set explicitly
- All jobs: no continue-on-error: true
- Cache keys include hash of relevant source file
- fetch-depth: 0 on all checkouts (needed for secret scan)

## Deliverables
- .github/workflows/ci.yml (main pipeline, all 8 jobs)
- .github/workflows/release.yml (release-gate job)
- .github/workflows/secret-scan.yml (scheduled scan)
- .github/CODEOWNERS
- .github/pull_request_template.md (with test checklist)
- README.md: CI status badge + coverage badge
- docs/ci_architecture.md (job DAG description)
