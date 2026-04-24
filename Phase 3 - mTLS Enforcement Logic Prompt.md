# Phase 3: mTLS Enforcement Logic — Prompt

## Context
Your REST API server from Phase 2 is running with mTLS. Now implement application-layer enforcement: reject clients with missing or untrusted certs at the TLS layer, and add identity-based authorization using the client certificate CN.

## Task
Extend the Phase 2 server with strict mTLS enforcement logic and CN-based authorization middleware. The server should differentiate between "no cert provided," "invalid cert," and "cert CN not in allowlist."

## Requirements

### 1. TLS-Layer Rejection
- Confirm that `ssl.CERT_REQUIRED` causes Python's ssl module to reject any connection that doesn't present a valid cert signed by the CA
- Add a clear error log entry when a TLS handshake fails
- Document what the client sees: connection reset, SSL error, etc.

### 2. CN Extraction Middleware
Write a middleware function (FastAPI dependency or Flask before_request hook) that:
- Reads the peer certificate from the underlying SSL socket
- Extracts the Common Name (CN) field from the Subject
- Attaches it to the request context (e.g., `request.state.client_cn`)

### 3. CN Allowlist Authorization
- Define an `ALLOWED_CNS` list in a config section (e.g., `["client-01", "client-02"]`)
- In the middleware, check if the extracted CN is in the allowlist
- If not, return HTTP 403 with body: `{"error": "forbidden", "cn": "<extracted_cn>"}`
- If yes, allow the request to proceed

### 4. Test Matrix
Document the expected behavior for each scenario:

| Scenario                             | TLS Result       | HTTP Result |
|--------------------------------------|------------------|-------------|
| Valid cert, CN in allowlist          | Handshake OK     | 200         |
| Valid cert, CN NOT in allowlist      | Handshake OK     | 403         |
| No client cert presented             | Handshake FAIL   | N/A         |
| Cert signed by unknown CA            | Handshake FAIL   | N/A         |

## Deliverables
- Updated `server.py` with CN extraction middleware and allowlist check
- A `config.py` or inline config block for the allowlist
- Log samples showing each scenario
- Explanation of where enforcement happens (TLS layer vs. application layer)

## Constraints
- CN extraction must use the raw socket peer cert, not any third-party library
- 403 response must be JSON
- Middleware must not break the existing /health endpoint
