# T9 — Mutation Testing + Dead Code Analysis

## Agent Header
[ACTIVE SKILLS]: SKILL-04 (Test Engineer)
[CURRENT PHASE]: T9 — Mutation Testing + Dead Code Analysis
[GIT BRANCH]: feature/test-t9-mutation

---

## Context
Green tests don't prove good tests. Mutation testing deliberately breaks
source code in small ways and checks whether tests catch it. A surviving
mutation means a test blind spot.

## Part 1 — mutmut Setup and Baseline
Configure mutmut.cfg:
  [mutmut]
  paths_to_mutate = server/
  runner = python -m pytest tests/ -m "unit or integration" -x -q
  tests_dir = tests/
  backup = False

Run: mutmut run
Generate HTML: mutmut html

## Part 2 — Fix Test Gaps from Surviving Mutations

For each surviving mutation in server/middleware.py:
- Identify the missing assertion
- Write a new test that kills the mutation
- Target: 0 surviving mutations in middleware.py

For server/config.py: same, target 0 survivors

For server/server.py: document accepted survivors with justification,
target <= 5 accepted survivors

## Part 3 — Specific Mutation Categories to Kill

MU1. Boundary condition: cn in ALLOWED_CNS -> cn not in ALLOWED_CNS
     Must be caught (proves an allowed CN actually gets through)

MU2. Comparison operators: status == 403 -> status == 404
     Write tests that verify EXACT status codes, not just >= 400

MU3. Boolean mutations: ssl.CERT_REQUIRED -> ssl.CERT_OPTIONAL
     Must be caught by the no-cert negative test

MU4. String literal: "forbidden" -> "forbiddin"
     Contract tests must assert the exact error key value

MU5. Return value: return cn -> return None in extract_cn
     Caught by unit tests asserting exact returned value

## Part 4 — vulture Dead Code Analysis
Run: vulture server/ tests/ --min-confidence 80

For each reported item:
- Genuinely unused: remove it, add test documenting intended behaviour
- False positive: add to whitelist.py with justification comment
Target: 0 confirmed dead code items in server/

## Part 5 — Test Quality Metrics Report
docs/test_quality_report.md:
- Mutation score: X/Y mutations killed (percentage)
- Surviving mutations: list with justification per accepted survivor
- Dead code findings and disposition
- Coverage breakdown by module
- Benchmark: what % of bugs would this suite catch (mutation score as proxy)

## Deliverables
- mutmut.cfg / setup.cfg [mutmut] section
- tests/test_mutation_targets.py (new tests to kill survivors)
- whitelist.py (vulture whitelist)
- docs/test_quality_report.md
- Makefile: make mutation, make deadcode
- requirements-dev.txt: add mutmut, vulture

## Constraints
- Mutation testing is slow — NOT in make test-all. Run manually or weekly CI.
- Target mutation score: >= 80% (industry standard for security-critical code)
- Do not weaken existing assertions to make mutations "not applicable"
  Add new assertions, never remove existing ones
