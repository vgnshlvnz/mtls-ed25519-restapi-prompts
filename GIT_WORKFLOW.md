# Git Workflow — mTLS REST API with ED25519
# Extensive Branch Strategy, Commit Conventions & CI Gates

---

## 1. Repository Initialization

```bash
# Initialize repo
mkdir mtls-ed25519-api && cd mtls-ed25519-api
git init
git branch -M main

# Set up .gitignore BEFORE any other file
cat > .gitignore << 'EOF'
# Private keys — NEVER commit these
pki/**/*.key
pki/**/*.pem
*.key
*.p12
*.pfx

# OpenSSL CA database files (contain serial/index — sensitive)
pki/ca/index.txt
pki/ca/index.txt.attr
pki/ca/serial
pki/ca/crlnumber
pki/ca/newcerts/

# Python
__pycache__/
*.pyc
*.pyo
.venv/
venv/
.env
*.egg-info/
dist/
build/

# Test artifacts
.pytest_cache/
.coverage
htmlcov/

# Editor
.vscode/
.idea/
*.swp
*.swo

# OS
.DS_Store
Thumbs.db

# Logs
*.log
logs/
EOF

# Commit the safety net first
git add .gitignore
git commit -m "chore: initialize repo with .gitignore — protect private keys"
```

---

## 2. Branch Model

```
main
 └── develop
      ├── feature/phase-1-pki-setup
      ├── feature/phase-2-api-server
      ├── feature/phase-3-enforcement
      ├── feature/phase-4-client-testing
      └── feature/phase-5-hardening

      hotfix/
      ├── hotfix/fix-crl-loading          (emergency fixes to main)
      └── hotfix/fix-cert-path-typo

      release/
      └── release/v1.0.0                  (release candidates)
```

### Branch Rules

| Branch | Protected | Who merges | Direct push |
|--------|-----------|------------|-------------|
| `main` | YES | Release manager only | NO |
| `develop` | YES | Via PR only | NO |
| `feature/*` | NO | Author via PR | YES |
| `hotfix/*` | NO | Author via PR | YES |
| `release/*` | NO | Release manager | YES |

### Create the develop branch

```bash
git checkout -b develop
git push -u origin develop
```

---

## 3. Phase Branch Lifecycle

Every phase follows this exact lifecycle. Replace `N` and `name` accordingly.

```bash
# ── STEP 1: Start phase branch from develop ──────────────────────────────────
git checkout develop
git pull origin develop
git checkout -b feature/phase-N-<short-name>

# Example for Phase 1:
git checkout -b feature/phase-1-pki-setup

# ── STEP 2: Work in small, logical commits (see Section 4) ───────────────────
# ... do work ...
git add <files>
git commit -m "<type>(phase-N): <description>"

# ── STEP 3: Keep branch up to date with develop (rebase preferred) ───────────
git fetch origin
git rebase origin/develop
# Resolve conflicts if any, then:
git rebase --continue

# ── STEP 4: Push branch ───────────────────────────────────────────────────────
git push -u origin feature/phase-N-<short-name>

# ── STEP 5: Open Pull Request → develop ──────────────────────────────────────
# Title: "Phase N: <Phase Name>"
# Description: use PR template (Section 7)

# ── STEP 6: After PR approval, squash-merge or rebase-merge into develop ─────
git checkout develop
git merge --no-ff feature/phase-N-<short-name> -m "feat: merge phase-N — <phase name>"
git push origin develop

# ── STEP 7: Delete feature branch ────────────────────────────────────────────
git branch -d feature/phase-N-<short-name>
git push origin --delete feature/phase-N-<short-name>
```

---

## 4. Commit Message Convention

Follows **Conventional Commits** (https://www.conventionalcommits.org).

### Format
```
<type>(<scope>): <short description>

[optional body — wrap at 72 chars]

[optional footer: BREAKING CHANGE, Closes #N, Co-authored-by]
```

### Types

| Type | When to use |
|------|-------------|
| `feat` | New feature or deliverable (new cert, new endpoint, new script) |
| `fix` | Bug fix in existing code |
| `security` | Security-specific change (TLS config, key permissions, CRL) |
| `test` | Adding or modifying tests |
| `refactor` | Code restructure, no behavior change |
| `docs` | README, comments, docstrings only |
| `chore` | Build system, CI, tooling, .gitignore |
| `style` | Formatting, linting fixes |
| `perf` | Performance improvement |

### Scopes (use these consistently)

| Scope | Covers |
|-------|--------|
| `pki` | OpenSSL commands, cert files, pki_setup.sh |
| `server` | FastAPI server, ssl context, endpoints |
| `middleware` | CN extraction, allowlist enforcement |
| `client` | client_test.py, client_async.py, curl |
| `tests` | negative_tests.sh, pytest fixtures |
| `crl` | Certificate revocation list management |
| `hardening` | Pinning, short-lived certs, renewal scripts |
| `makefile` | Makefile targets |
| `ci` | GitHub Actions, pre-commit hooks |
| `deps` | requirements.txt, pyproject.toml |

### Phase-by-Phase Commit Sequence

**Phase 1 — PKI Setup**
```bash
git commit -m "chore(pki): create pki/ directory structure with .gitkeep"
git commit -m "feat(pki): add pki_setup.sh — generate CA, server, client ED25519 keys"
git commit -m "security(pki): set chmod 600 on all private keys in pki_setup.sh"
git commit -m "feat(pki): add SAN extension config for server cert (localhost + 127.0.0.1)"
git commit -m "test(pki): add verify step — `openssl verify` for server and client certs"
git commit -m "docs(pki): add Phase 1 completion notes to README"
```

**Phase 2 — REST API Server**
```bash
git commit -m "chore(deps): add requirements.txt — fastapi uvicorn httpx ruff"
git commit -m "feat(server): add server.py with SSLContext CERT_REQUIRED configuration"
git commit -m "security(server): enforce TLS 1.2 minimum via context.minimum_version"
git commit -m "feat(server): implement GET /health endpoint"
git commit -m "feat(server): implement GET /data and POST /data endpoints"
git commit -m "feat(server): add structured request logging with client CN placeholder"
git commit -m "docs(server): add module docstring and inline security comments"
```

**Phase 3 — Enforcement**
```bash
git commit -m "feat(middleware): add middleware.py — CN extraction from SSL socket"
git commit -m "feat(middleware): implement ALLOWED_CNS allowlist check"
git commit -m "security(middleware): return 403 JSON on CN not in allowlist"
git commit -m "feat(middleware): attach client_cn to request.state for downstream use"
git commit -m "test(middleware): add unit test stub for CN extraction mock"
git commit -m "docs(middleware): document TLS-layer vs app-layer enforcement split"
```

**Phase 4 — Client Testing**
```bash
git commit -m "test(client): add client_test.py — synchronous requests positive tests"
git commit -m "test(client): add client_async.py — async httpx concurrent tests"
git commit -m "test(tests): add negative_tests.sh — ind-cert and rogue-cert scenarios"
git commit -m "test(tests): add 403 test case — valid cert, CN not in allowlist"
git commit -m "docs(tests): add test results table to README"
```

**Phase 5 — Hardening**
```bash
git commit -m "feat(crl): extend pki_setup.sh with CA database and CRL initialization"
git commit -m "feat(crl): add revoke_client.sh — revoke cert and regenerate CRL"
git commit -m "security(server): configure ssl context to load and check CRL"
git commit -m "feat(hardening): add renew_client_cert.sh — atomic cert renewal"
git commit -m "chore(hardening): add cron expression and systemd timer unit for renewal"
git commit -m "security(hardening): add pinned_client.py — SHA-256 cert pinning via hashlib"
git commit -m "feat(makefile): add Makefile with pki/server/test/revoke/renew/clean targets"
git commit -m "docs: finalize README.md with quickstart, feature table, and per-phase notes"
git commit -m "chore(ci): add pre-commit config — ruff, shellcheck, no-key-leak check"
```

---

## 5. Repository Structure (Full)

```
mtls-ed25519-api/
│
├── .gitignore
├── .pre-commit-config.yaml
├── Makefile
├── README.md
├── requirements.txt
│
├── pki/                          # Generated at runtime — keys gitignored
│   ├── ca/
│   │   ├── ca.crt                # CA cert (committed — public)
│   │   ├── ca.key                # GITIGNORED — private key
│   │   ├── ca.crl                # CRL (committed — public)
│   │   ├── ca.cnf                # OpenSSL CA config (committed)
│   │   └── newcerts/             # GITIGNORED — signed cert archive
│   ├── server/
│   │   ├── server.crt            # Server cert (committed — public)
│   │   ├── server.key            # GITIGNORED — private key
│   │   └── server.csr            # CSR (ephemeral — gitignored optional)
│   └── client/
│       ├── client.crt            # Client cert (committed — public)
│       ├── client.key            # GITIGNORED — private key
│       └── client.csr            # CSR (ephemeral — gitignored optional)
│
├── scripts/
│   ├── pki_setup.sh              # Phase 1: full PKI generation
│   ├── revoke_client.sh          # Phase 5: revoke + CRL regen
│   └── renew_client_cert.sh      # Phase 5: atomic cert renewal
│
├── server/
│   ├── __init__.py
│   ├── server.py                 # Phase 2: FastAPI + SSL server
│   ├── middleware.py             # Phase 3: CN extraction + allowlist
│   └── config.py                 # Phase 3: ALLOWED_CNS, cert paths
│
├── client/
│   ├── client_test.py            # Phase 4: sync requests client
│   ├── client_async.py           # Phase 4: async httpx client
│   └── pinned_client.py          # Phase 5: cert-pinned client
│
└── tests/
    ├── negative_tests.sh         # Phase 4: shell negative test suite
    ├── test_middleware.py        # Phase 3: middleware unit tests
    └── conftest.py               # pytest fixtures
```

---

## 6. .pre-commit-config.yaml

Save this at the project root. Run `pre-commit install` after cloning.

```yaml
# .pre-commit-config.yaml
repos:
  # Prevent accidental private key commits
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v4.5.0
    hooks:
      - id: check-added-large-files
        args: ['--maxkb=500']
      - id: check-merge-conflict
      - id: end-of-file-fixer
      - id: trailing-whitespace
      - id: mixed-line-ending

  # Block any file matching private key patterns
  - repo: local
    hooks:
      - id: no-private-keys
        name: Block private key files
        language: pygrep
        entry: "-----BEGIN (EC |RSA |OPENSSH )?PRIVATE KEY-----"
        types: [text]
        stages: [commit]
        pass_filenames: true

      - id: no-key-files
        name: Block .key file commits
        language: fail
        entry: "Private key files (.key) must not be committed"
        files: '\.key$'
        stages: [commit]

  # Python linting
  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.4.2
    hooks:
      - id: ruff
        args: [--fix]
      - id: ruff-format

  # Shell script linting
  - repo: https://github.com/shellcheck-py/shellcheck-py
    rev: v0.10.0.1
    hooks:
      - id: shellcheck
        files: \.(sh)$
```

---

## 7. Pull Request Template

Save this as `.github/pull_request_template.md`.

```markdown
## Phase: <!-- e.g. Phase 2 — REST API Server -->
## Branch: `feature/phase-N-<name>` → `develop`

---

### Summary
<!-- One paragraph describing what this PR implements -->

### Deliverables Checklist
<!-- Tick off everything from the phase prompt -->
- [ ] Deliverable 1
- [ ] Deliverable 2
- [ ] Deliverable 3

### Security Review
- [ ] No private keys committed (check `git log --all -- '*.key'`)
- [ ] No `ssl.CERT_NONE` or `verify=False` in any file
- [ ] All new shell scripts pass `shellcheck`
- [ ] All Python files pass `ruff check`
- [ ] TLS minimum version is enforced (1.2+)

### Testing Evidence
<!-- Paste output of test run, or describe manual verification steps -->
```
<paste output here>
```

### Files Changed
<!-- Auto-filled by GitHub, but list key ones here -->
- `server/server.py` — ...
- `scripts/pki_setup.sh` — ...

### Handoff Notes for Next Phase
<!-- What does the next phase agent need to know? -->
```

---

## 8. Tagging & Release Strategy

```bash
# After all 5 phases are merged into develop and tested:

# Cut a release branch
git checkout develop
git pull origin develop
git checkout -b release/v1.0.0

# Final polish: bump version in README, update CHANGELOG
git commit -m "chore(release): bump version to 1.0.0"

# Merge release branch into main
git checkout main
git merge --no-ff release/v1.0.0 -m "release: v1.0.0 — mTLS ED25519 API all phases complete"

# Tag main
git tag -a v1.0.0 -m "v1.0.0: All 5 phases complete
- Phase 1: PKI Setup (ED25519 CA, server, client certs)
- Phase 2: FastAPI server with ssl.CERT_REQUIRED
- Phase 3: CN-based allowlist enforcement
- Phase 4: Positive + negative client test suite
- Phase 5: CRL, short-lived certs, pinning, Makefile automation"

git push origin main --tags

# Back-merge into develop
git checkout develop
git merge main
git push origin develop

# Tag convention:
#   v1.0.0 — full release
#   v1.0.0-phase1 — phase milestone tag (optional, for checkpoints)
```

### Phase Milestone Tags (optional)

```bash
# After each phase merges to develop, optionally tag the milestone:
git tag -a v0.1.0-phase1 -m "Phase 1 complete: PKI setup"
git tag -a v0.2.0-phase2 -m "Phase 2 complete: REST API server"
git tag -a v0.3.0-phase3 -m "Phase 3 complete: mTLS enforcement"
git tag -a v0.4.0-phase4 -m "Phase 4 complete: client test suite"
git tag -a v1.0.0-phase5 -m "Phase 5 complete: hardening"
git push origin --tags
```

---

## 9. GitHub Actions CI (Optional but Recommended)

Save as `.github/workflows/ci.yml`.

```yaml
name: CI

on:
  push:
    branches: [develop, 'feature/**']
  pull_request:
    branches: [develop, main]

jobs:
  lint:
    name: Lint
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: '3.11'
      - name: Install ruff
        run: pip install ruff
      - name: Run ruff
        run: ruff check . && ruff format --check .
      - name: Run shellcheck
        run: |
          sudo apt-get install -y shellcheck
          find scripts tests -name "*.sh" -exec shellcheck {} +

  security-scan:
    name: Secret Scan
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - name: Scan for private keys in history
        run: |
          git log --all --full-history -- '*.key' | grep -c commit && \
          echo "FAIL: .key files found in git history" && exit 1 || \
          echo "PASS: No .key files in git history"

  test:
    name: Unit Tests
    runs-on: ubuntu-latest
    needs: lint
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: '3.11'
      - name: Install dependencies
        run: pip install -r requirements.txt pytest
      - name: Run unit tests
        run: pytest tests/ -v --tb=short

  pki-smoke-test:
    name: PKI Setup Smoke Test
    runs-on: ubuntu-latest
    needs: lint
    steps:
      - uses: actions/checkout@v4
      - name: Install openssl
        run: sudo apt-get install -y openssl
      - name: Run pki_setup.sh
        run: bash scripts/pki_setup.sh
      - name: Verify cert chains
        run: |
          openssl verify -CAfile pki/ca/ca.crt pki/server/server.crt
          openssl verify -CAfile pki/ca/ca.crt pki/client/client.crt
```

---

## 10. Quick Reference Cheatsheet

```bash
# ── Daily workflow ────────────────────────────────────────────────────────────
git status                              # Check state
git fetch origin                        # Sync remote refs
git rebase origin/develop               # Stay current with develop

# ── Commit helpers ───────────────────────────────────────────────────────────
git add -p                              # Stage hunks interactively
git commit --amend --no-edit            # Fix last commit (before push)
git log --oneline --graph --all         # Visual branch history

# ── Undo helpers ─────────────────────────────────────────────────────────────
git reset HEAD~1 --soft                 # Undo last commit, keep changes staged
git restore <file>                      # Discard working tree changes
git stash push -m "wip: description"    # Stash with label
git stash pop                           # Restore stash

# ── Safety checks ────────────────────────────────────────────────────────────
git log --all --full-history -- '*.key' # Scan history for .key files
git grep -r 'CERT_NONE'                 # Scan for insecure TLS config
git grep -r 'verify=False'              # Scan for disabled cert verification

# ── Branch cleanup ───────────────────────────────────────────────────────────
git branch -d feature/phase-N-<name>   # Delete local branch after merge
git push origin --delete feature/...   # Delete remote branch
git remote prune origin                 # Clean up stale remote refs

# ── Emergency: scrub accidental key commit ───────────────────────────────────
# WARNING: rewrites history — coordinate with team first
git filter-branch --force --index-filter \
  'git rm --cached --ignore-unmatch pki/**/*.key' \
  --prune-empty --tag-name-filter cat -- --all
git push origin --force --all
```

