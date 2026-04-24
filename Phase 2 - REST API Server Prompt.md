# Phase 2: REST API Server — Prompt

## Context
You have a working PKI from Phase 1 (CA cert, server cert+key, client cert+key). Now build a REST API server that enforces mTLS using Python's ssl module.

## Task
Build a production-style Python REST API server that loads the server certificate and private key, requires client certificate authentication via ssl.CERT_REQUIRED, and exposes a small set of endpoints.

## Requirements

### 1. Framework & TLS Wrapping
- Use FastAPI (preferred) or Flask
- Wrap with Python's built-in `ssl.SSLContext`
- Set `ssl_version` to TLS 1.2 minimum (prefer TLS 1.3)
- Load server cert: `pki/server/server.crt`
- Load server key: `pki/server/server.key`
- Set CA cert for client verification: `pki/ca/ca.crt`
- Set `verify_mode = ssl.CERT_REQUIRED`

### 2. Endpoints
Implement the following three endpoints:

| Method | Path       | Description                                      |
|--------|------------|--------------------------------------------------|
| GET    | /health    | Returns `{"status": "ok", "tls": true}`          |
| GET    | /data      | Returns a sample JSON payload (mock sensor data) |
| POST   | /data      | Accepts a JSON body, echoes it back with timestamp |

### 3. Request Logging
- Log each incoming request: method, path, client CN (extracted from cert), timestamp
- Use Python's `logging` module (not print)

## Deliverables
- Full Python source code for the server (`server.py`)
- A `requirements.txt` file
- Instructions to run the server locally
- Example log output showing a successful mTLS connection with client CN logged

## Constraints
- Python 3.10+
- No third-party TLS libraries (e.g., no PyOpenSSL for the server-side wrapping)
- Server must bind to `127.0.0.1:8443`
- Code must be clean and commented
