# Phase 4: Client Testing — Prompt

## Context
Your mTLS server from Phases 2 and 3 is running at https://127.0.0.1:8443. You have the CA cert, client cert, and client key from Phase 1. Now write all client test scenarios — both positive (should succeed) and negative (should fail at TLS or return 403).

## Task
Produce comprehensive client test code and curl commands covering all mTLS scenarios. Include both happy-path and failure cases.

## Requirements

### 1. curl Tests
Write curl commands for each of the following scenarios:

**Positive tests (expect HTTP 2xx):**
- GET /health with valid client cert
- GET /data with valid client cert
- POST /data with valid client cert and JSON body

**Negative tests (expect TLS failure or HTTP 4xx):**
- Hit the API with no client cert (expect SSL handshake error)
- Hit the API with a self-signed cert not from our CA (expect SSL handshake error)
- Hit the API with a valid cert but CN not in allowlist (expect HTTP 403)

For each curl command, include:
- The exact command with `--cert`, `--key`, `--cacert` flags
- The expected output / error message
- Explanation of what's being tested

### 2. Python requests Client
Write a `client_test.py` script using the `requests` library that:
- Performs GET /health, GET /data, POST /data with the valid client cert
- Prints the response status code and JSON body
- Uses the `cert=('pki/client/client.crt', 'pki/client/client.key')` tuple
- Passes `verify='pki/ca/ca.crt'` for server cert verification

### 3. Python httpx Client (Async)
Write an async `client_async.py` using `httpx` that:
- Sends the same three requests concurrently using `asyncio.gather`
- Uses `httpx.AsyncClient` with the `cert` and `verify` parameters
- Prints results as they arrive

### 4. Negative Test Script
Write a `negative_tests.sh` shell script that:
- Attempts connection with no cert
- Attempts connection with a rogue self-signed cert (generate inline)
- Checks exit codes and prints PASS/FAIL for each

## Deliverables
- All curl commands with annotations
- `client_test.py` (synchronous)
- `client_async.py` (async httpx)
- `negative_tests.sh`
- Table summarizing expected vs. actual results for each test

## Constraints
- Python 3.10+
- Use `requests` >= 2.28 and `httpx` >= 0.24
- All scripts must be self-contained and runnable without modification (assuming PKI files are in place)
