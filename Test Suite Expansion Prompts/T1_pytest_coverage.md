# T1 — pytest Migration + Coverage Baseline

## Agent Header
[ACTIVE SKILLS]: SKILL-04 (Test Engineer)
[CURRENT PHASE]: T1 — pytest Migration + Coverage Baseline
[GIT BRANCH]: feature/test-t1-pytest-coverage

---

## Context
The project currently has 8 unit tests in tests/test_middleware.py using
stdlib unittest, plus shell-based integration tests. The async and sync
Python client scripts are manual runners, not integrated into pytest.
There are no coverage reports and no pytest configuration.

## Task
Migrate the full Python test surface to pytest and establish a coverage
baseline that all future phases must maintain or improve.

## Requirements

### 1. pytest configuration
Create pytest.ini (or pyproject.toml [tool.pytest.ini_options]) with:
- testpaths = ["tests"]
- asyncio_mode = "auto" (for pytest-asyncio)
- addopts = "--tb=short --strict-markers -v"
- markers: unit, integration, e2e, slow, security, performance

### 2. Migrate test_middleware.py
- Convert all 8 unittest.TestCase tests to pytest functions
- Use @pytest.mark.unit on all
- Preserve every assertion exactly
- Add parametrize where test data is varied (ExtractCNTests has natural
  parametrize candidates: valid CN, None, empty dict, missing CN, duplicate CN)
- Add 5 new edge-case unit tests:
  a. extract_cn with a cert where CN contains unicode (e.g. "клиент-01")
  b. extract_cn where Subject tuple is malformed (wrong nesting depth)
  c. subject_fingerprint with a cert that has only OU, no CN
  d. extract_cn where commonName value is an empty string ""
  e. subject_fingerprint called 1000 times with same input — assert no variance

### 3. Integrate client tests into pytest
Write tests/test_client_sync.py:
- @pytest.mark.integration
- Uses requests.Session with the real PKI files
- Session-scoped fixture that starts the server subprocess, yields, terminates
- Assert status code AND response body shape for each of the 3 scenarios

Write tests/test_client_async.py:
- @pytest.mark.integration
- Uses httpx.AsyncClient + pytest-asyncio
- Same 3 endpoints, concurrent via asyncio.gather
- Assert elapsed time for all 3 < 500ms total (regression guard)

### 4. Coverage configuration
Add .coveragerc:
- source = ["server"]
- omit = ["venv/*", "tests/*"]
- branch = true
- fail_under = 70

### 5. requirements-dev.txt additions
Add: pytest, pytest-asyncio, pytest-cov, pytest-timeout, pytest-xdist

### 6. Makefile targets
make test-unit          -> pytest -m unit
make test-integration   -> pytest -m integration
make test-cov           -> pytest --cov=server --cov-report=html --cov-report=term-missing
make test-all           -> make test-unit && make test-integration

## Deliverables
- pytest.ini or pyproject.toml section
- tests/test_middleware.py (migrated + parametrized + 5 new = ~13 tests)
- tests/test_client_sync.py (3 integration tests + server fixture)
- tests/test_client_async.py (3 async integration tests)
- tests/conftest.py (shared fixtures: server_process, pki_paths, ssl_context)
- .coveragerc
- requirements-dev.txt updated
- Makefile updated
- README section: "Running the test suite"

## Constraints
- No test may use verify=False or CERT_NONE
- Server fixture must bind a random port if 8443 is occupied
- All tests must pass with make test-all from a clean venv
- Coverage must be >= 70% on first run
