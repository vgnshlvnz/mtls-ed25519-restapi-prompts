# MASTER EXECUTION INSTRUCTIONS
# mTLS REST API with ED25519 — Complete Build Guide
# ============================================================
# READ THIS FILE FIRST. IT TIES EVERY OTHER FILE TOGETHER.
# ============================================================

---

## How This Document Works

This is the single entry point for building the entire mTLS REST API
project from a blank machine to a hardened, version-controlled, production-
grade implementation. Every other file in this folder is referenced by
name and purpose below.

Work through this document top to bottom. Do not skip sections. Do not
start a new phase before the current phase passes its exit criteria.

---

## Document Map (All Files in This Folder)

| File | Role | When to Use |
|------|------|-------------|
| `MASTER_INSTRUCTIONS.md` | This file — execution guide | Read first, keep open throughout |
| `AGENT_SKILLS.md` | AI agent configuration | Paste into agent at start of every session |
| `GIT_WORKFLOW.md` | Git branch/commit/CI strategy | Reference during every commit and PR |
| `Phase 1 - PKI Setup Prompt.md` | Phase 1 task prompt | Paste into agent for Phase 1 |
| `Phase 2 - REST API Server Prompt.md` | Phase 2 task prompt | Paste into agent for Phase 2 |
| `Phase 3 - mTLS Enforcement Logic Prompt.md` | Phase 3 task prompt | Paste into agent for Phase 3 |
| `Phase 4 - Client Testing Prompt.md` | Phase 4 task prompt | Paste into agent for Phase 4 |
| `Phase 5 - Hardening Prompt.md` | Phase 5 task prompt | Paste into agent for Phase 5 |

---

## Prerequisites

Complete all of these before opening any phase prompt.

### Machine Requirements
```
OS:       Linux (Ubuntu 22.04+ recommended) or macOS 13+
RAM:      4 GB minimum
Python:   3.11 or higher   →  python3 --version
OpenSSL:  3.x               →  openssl version
Git:      2.40+             →  git --version
Make:     GNU Make 4+       →  make --version
```

### Install system dependencies (Ubuntu/Debian)
```bash
sudo apt-get update
sudo apt-get install -y openssl git make python3.11 python3.11-venv shellcheck
```

### Install system dependencies (macOS)
```bash
brew install openssl git make python@3.11 shellcheck
```

### Install Python tooling
```bash
pip install pre-commit ruff
```

### Verify everything
```bash
python3 --version     # must be 3.11+
openssl version        # must be 3.x
git --version          # must be 2.40+
shellcheck --version   # must be present
ruff --version         # must be present
pre-commit --version   # must be present
```

---

## One-Time Repository Setup

Do this ONCE before Phase 1. Never repeat.

```bash
# 1. Create and enter project directory
mkdir mtls-ed25519-api && cd mtls-ed25519-api

# 2. Initialize Git (see GIT_WORKFLOW.md § 1 for the full .gitignore)
git init
git branch -M main

# 3. Create .gitignore — CRITICAL: do this before any other file
#    Copy the full .gitignore block from GIT_WORKFLOW.md § 1
#    Minimum required entries:
cat > .gitignore << 'EOF'
pki/**/*.key
pki/**/*.pem
*.key
*.p12
*.pfx
pki/ca/index.txt
pki/ca/index.txt.attr
pki/ca/serial
pki/ca/crlnumber
pki/ca/newcerts/
__pycache__/
*.pyc
.venv/
venv/
.env
*.log
logs/
.DS_Store
EOF

# 4. First commit
git add .gitignore
git commit -m "chore: initialize repo with .gitignore — protect private keys"

# 5. Create develop branch
git checkout -b develop
git push -u origin develop   # skip if no remote yet

# 6. Create Python virtual environment
python3 -m venv venv
source venv/bin/activate

# 7. Install pre-commit hooks (uses .pre-commit-config.yaml from GIT_WORKFLOW.md § 6)
#    Create the file first, then:
pre-commit install

# 8. Verify the repo state
git log --oneline
git branch
```

---

## Phase Execution Protocol

Every phase follows the same 8-step pattern. Read this once, then
apply it for each of the 5 phases below.

```
STEP 1  Open a fresh agent session
STEP 2  Load AGENT_SKILLS.md as system context (paste entire file)
STEP 3  Fill in [CURRENT PHASE] and [ACTIVE SKILLS] in the header
STEP 4  Paste the phase prompt file content after the header
STEP 5  Let the agent produce all deliverables
STEP 6  Review each file — check security invariants (see checklist below)
STEP 7  Commit using the exact messages in GIT_WORKFLOW.md § 4
STEP 8  Verify exit criteria before starting the next phase
```

### Security Invariant Checklist (run after every agent session)
```bash
# No private keys staged or tracked
git status | grep '\.key' && echo "FAIL: .key file detected" || echo "PASS"

# No insecure TLS config in Python files
git grep -r 'CERT_NONE\|CERT_OPTIONAL\|verify=False' --include="*.py" \
  && echo "FAIL: insecure TLS found" || echo "PASS"

# No print() in server code
git grep -r '^print(' server/ --include="*.py" \
  && echo "FAIL: print() in server code" || echo "PASS"

# No bare except
git grep -rn 'except:$' --include="*.py" \
  && echo "FAIL: bare except found" || echo "PASS"

# All shell scripts pass shellcheck
find scripts tests -name "*.sh" -exec shellcheck {} + \
  && echo "PASS: shellcheck clean" || echo "FAIL: shellcheck errors"

# Python linting
ruff check . && echo "PASS: ruff clean" || echo "FAIL: ruff errors"
```

---

## Phase 1 — PKI Setup

**Source file:** `Phase 1 - PKI Setup Prompt.md`
**Agent skill:** `SKILL-01 (PKI Engineer)`
**Git branch:** `feature/phase-1-pki-setup`
**Estimated time:** 30–60 minutes

### Pre-flight
```bash
git checkout develop && git status
git checkout -b feature/phase-1-pki-setup
```

### Agent Invocation Header
```
[AGENT SKILL LOAD]: mtls-ed25519-api
[ACTIVE SKILLS]: SKILL-01 (PKI Engineer)
[CURRENT PHASE]: Phase 1 — PKI Setup
[GIT BRANCH]: feature/phase-1-pki-setup
[TASK]: Execute the following phase prompt in full.
        Produce all deliverables. Commit each logical unit separately.
        Do not proceed to Phase 2 without explicit instruction.

--- BEGIN PHASE PROMPT ---
<paste Phase 1 - PKI Setup Prompt.md content here>
--- END PHASE PROMPT ---
```

### Expected Deliverables
```
scripts/pki_setup.sh  pki/ca/ca.crt  pki/server/server.crt  pki/client/client.crt  pki/ca/ca.cnf
```

### Commit Sequence
```bash
git commit -m "chore(pki): create pki/ directory structure with .gitkeep"
git commit -m "feat(pki): add pki_setup.sh — generate CA, server, client ED25519 keys"
git commit -m "security(pki): set chmod 600 on all private keys in pki_setup.sh"
git commit -m "feat(pki): add SAN extension config for server cert"
git commit -m "test(pki): add verify step — openssl verify for both certs"
git commit -m "docs(pki): add Phase 1 completion notes to README"
```

### Phase 1 Exit Criteria
```bash
bash scripts/pki_setup.sh
openssl verify -CAfile pki/ca/ca.crt pki/server/server.crt
openssl verify -CAfile pki/ca/ca.crt pki/client/client.crt
openssl x509 -in pki/server/server.crt -noout -text | grep "ED25519"
stat -c "%a %n" pki/ca/ca.key pki/server/server.key pki/client/client.key
git ls-files pki/ | grep '\.key' && echo "FAIL: key tracked" || echo "PASS"
shellcheck scripts/pki_setup.sh
```

### Merge
```bash
git checkout develop
git merge --no-ff feature/phase-1-pki-setup -m "feat: merge phase-1 — PKI setup"
git push origin develop && git branch -d feature/phase-1-pki-setup
git tag -a v0.1.0-phase1 -m "Phase 1 complete"
```

---

## Phase 2 — REST API Server

**Source file:** `Phase 2 - REST API Server Prompt.md`
**Skill:** `SKILL-02 (Python API Developer)`
**Branch:** `feature/phase-2-api-server`
**Depends on:** Phase 1 exit criteria all green

```bash
git checkout develop && git pull origin develop
git checkout -b feature/phase-2-api-server
pip install -r requirements.txt
```

Agent header:
```
[AGENT SKILL LOAD]: mtls-ed25519-api
[ACTIVE SKILLS]: SKILL-02 (Python API Developer)
[CURRENT PHASE]: Phase 2 — REST API Server
[GIT BRANCH]: feature/phase-2-api-server
[TASK]: Execute phase prompt. Do not proceed to Phase 3 without explicit instruction.

--- BEGIN PHASE PROMPT ---
<paste Phase 2 - REST API Server Prompt.md>
--- END PHASE PROMPT ---
```

Exit criteria:
```bash
python3 server/server.py & SERVER_PID=$!; sleep 2
curl -s --cert pki/client/client.crt --key pki/client/client.key \
  --cacert pki/ca/ca.crt https://127.0.0.1:8443/health
curl -s --cacert pki/ca/ca.crt https://127.0.0.1:8443/health
kill $SERVER_PID
ruff check server/
```

Merge:
```bash
git checkout develop
git merge --no-ff feature/phase-2-api-server -m "feat: merge phase-2 — FastAPI server"
git tag -a v0.2.0-phase2 -m "Phase 2 complete"
```

---

## Phase 3 — mTLS Enforcement

**Source:** `Phase 3 - mTLS Enforcement Logic Prompt.md`
**Skill:** `SKILL-03 (Security Enforcement Engineer)`
**Branch:** `feature/phase-3-enforcement`

```bash
git checkout develop && git pull origin develop
git checkout -b feature/phase-3-enforcement
```

Agent header:
```
[AGENT SKILL LOAD]: mtls-ed25519-api
[ACTIVE SKILLS]: SKILL-03 (Security Enforcement Engineer)
[CURRENT PHASE]: Phase 3 — mTLS Enforcement
[GIT BRANCH]: feature/phase-3-enforcement
[TASK]: Execute phase prompt. Do not proceed to Phase 4 without explicit instruction.

--- BEGIN PHASE PROMPT ---
<paste Phase 3 - mTLS Enforcement Logic Prompt.md>
--- END PHASE PROMPT ---
```

Exit criteria:
```bash
# Valid cert → 200; no cert → TLS error; rogue CN → 403
openssl genpkey -algorithm ed25519 -out /tmp/rogue.key
openssl req -new -key /tmp/rogue.key -subj "/CN=rogue/O=Lab/C=MY" -out /tmp/rogue.csr
openssl x509 -req -in /tmp/rogue.csr -CA pki/ca/ca.crt -CAkey pki/ca/ca.key -CAcreateserial -days 1 -out /tmp/rogue.crt
python3 server/server.py & SERVER_PID=$!; sleep 2
curl -s -o /dev/null -w "%{http_code}" --cert /tmp/rogue.crt --key /tmp/rogue.key --cacert pki/ca/ca.crt https://127.0.0.1:8443/health
kill $SERVER_PID
rm -f /tmp/rogue.*
pytest tests/test_middleware.py -v
```

Merge:
```bash
git checkout develop
git merge --no-ff feature/phase-3-enforcement -m "feat: merge phase-3 — CN enforcement"
git tag -a v0.3.0-phase3 -m "Phase 3 complete"
```

---

## Phase 4 — Client Testing

**Source:** `Phase 4 - Client Testing Prompt.md`
**Skill:** `SKILL-04 (Test Engineer)`
**Branch:** `feature/phase-4-client-testing`

```bash
git checkout develop && git pull origin develop
git checkout -b feature/phase-4-client-testing
pip install requests httpx pytest
```

Agent header:
```
[AGENT SKILL LOAD]: mtls-ed25519-api
[ACTIVE SKILLS]: SKILL-04 (Test Engineer)
[CURRENT PHASE]: Phase 4 — Client Testing
[GIT BRANCH]: feature/phase-4-client-testing
[TASK]: Execute phase prompt. Do not proceed to Phase 5 without explicit instruction.

--- BEGIN PHASE PROMPT ---
<paste Phase 4 - Client Testing Prompt.md>
--- END PHASE PROMPT ---
```

Exit criteria:
```bash
python3 server/server.py & SERVER_PID=$!; sleep 2
python3 client/client_test.py && echo "PASS" || echo "FAIL"
python3 client/client_async.py && echo "PASS" || echo "FAIL"
bash tests/negative_tests.sh && echo "PASS" || echo "FAIL"
kill $SERVER_PID
shellcheck tests/negative_tests.sh
```

Merge:
```bash
git checkout develop
git merge --no-ff feature/phase-4-client-testing -m "feat: merge phase-4 — test suite"
git tag -a v0.4.0-phase4 -m "Phase 4 complete"
```

---

## Phase 5 — Hardening

**Source:** `Phase 5 - Hardening Prompt.md`
**Skill:** `SKILL-05 (Hardening & Automation Engineer)`
**Branch:** `feature/phase-5-hardening`

```bash
git checkout develop && git pull origin develop
git checkout -b feature/phase-5-hardening
```

Agent header:
```
[AGENT SKILL LOAD]: mtls-ed25519-api
[ACTIVE SKILLS]: SKILL-05 (Hardening & Automation Engineer)
[CURRENT PHASE]: Phase 5 — Hardening
[GIT BRANCH]: feature/phase-5-hardening
[TASK]: Execute phase prompt. This is the final phase.

--- BEGIN PHASE PROMPT ---
<paste Phase 5 - Hardening Prompt.md>
--- END PHASE PROMPT ---
```

Exit criteria:
```bash
make pki && make server & sleep 2 && make test && make revoke && make renew && make clean
python3 server/server.py & SERVER_PID=$!; sleep 2
python3 client/pinned_client.py
kill $SERVER_PID
bash scripts/renew_client_cert.sh && test -s pki/client/client.crt && echo "PASS: atomic renewal"
find scripts -name "*.sh" -exec shellcheck {} +
```

Merge & release:
```bash
git checkout develop
git merge --no-ff feature/phase-5-hardening -m "feat: merge phase-5 — hardening"
git tag -a v1.0.0-phase5 -m "Phase 5 complete"
git checkout -b release/v1.0.0
git commit -m "chore(release): bump to v1.0.0" --allow-empty
git checkout main && git merge --no-ff release/v1.0.0 -m "release: v1.0.0"
git tag -a v1.0.0 -m "v1.0.0: All 5 phases complete"
git push origin main --tags
```

---

## Final Verification (All 10 must pass)

```bash
cd mtls-ed25519-api && source venv/bin/activate
echo "=== FINAL VERID��ATION ==="
git log --all --full-history -- '*.key' | grep -c commit && echo "FAIL 1" || echo "PASS 1: no keys in history"
git grep -r 'CERT_NONE\|verify=False' --include="*.py" && echo "FAIL 2" || echo "PASS 2: TLS clean"
ruff check . && echo "PASS 3: ruff" || echo "FAIL 3"
find scripts tests -name "*.sh" -exec shellcheck {} + && echo "PASS 4: shellcheck" || echo "FAIL 4"
openssl verify -CAfile pki/ca/ca.crt pki/server/server.crt && echo "PASS 5: cert chain" || echo "FAIL 5"
openssl x509 -in pki/server/server.crt -noout -text | grep -q ED25519 && echo "PASS 6: ED25519" || echo "FAIL 6"
python3 server/server.py & SERVER_PID=$!; sleep 2
python3 client/client_test.py && echo "PASS 7" || echo "FAIL 7"
kill $SERVER_PID
python3 server/server.py & SERVER_PID=$!; sleep 2
bash tests/negative_tests.sh && echo "PASS 8" || echo "FAIL 8"
kill $SERVER_PID
make clean && echo "PASS 9: make clean" || echo "FAIL 9"
git tag | grep -q v1.0.0 && echo "PASS 10: v1.0.0 tag" || echo "FAIL 10"
echo "=== END VERIFICATION ==="
```

---

## Troubleshooting

| Symptom | Fix |
|----------|------|
| `ED25519 not supported` | `sudo apt-get install openssl` (need v.1.1.1+)y
| `CERTIFICATE_VERIFY_FAILED` | Run `make pki` or `bash scripts/pki_setup.sh` |
| `Permission denied: pki/ca/ca.key` | `chmod 600 pki/**/*.key` |
| `Address already in use: 8443` | `lsof -ti:8443 | xargs kill -9` |
| `ruff: not found` | `source venv/bin/activate && pip install ruff` |
| Agent produced RSA keys | Start new session, paste AGENT_SKILLS.md first |
| `.key` accidentally committed | See emergency steps in GIT_WORKFLOW.md § 10 |

---

## Phase Summary Table

| Phase | Source File | Skill | Branch | Key Output | Gate |
|-------|-------------|-------|--------|-----------|------|
| 1 | Phase 1 - PKI Setup Prompt.md | SKILL-01 | phase-1-pki-setup | pki_setup.sh, all certs | openssl verify PASS |
| 2 | Phase 2 - REST API Server Prompt.md | SKILL-02 | phase-2-api-server | server.py | curl /health = 200 |
| 3 | Phase 3 - mTLS Enforcement Logic Prompt.md | SKILL-03 | phase-3-enforcement | middleware.py | 403 on unknown CN |
| 4 | Phase 4 - Client Testing Prompt.md | SKILL-04 | phase-4-client-testing | client_test.py, negative_tests.sh | all tests pass |
| 5 | Phase 5 - Hardening Prompt.md | SKILL-05 | phase-5-hardening | Makefile, pinned_client.py, CCL | make test passes |
