# Phase 5: Hardening — Prompt

## Context
Your mTLS REST API is functional and tested. Now harden it for production use: implement certificate revocation, short-lived certs with auto-renewal, cert pinning on the client, and automation tooling for the full PKI lifecycle.

## Task
Add production-grade hardening mechanisms to the existing mTLS setup. Each sub-task below is independent and can be implemented incrementally.

## Requirements

### 1. Certificate Revocation List (CRL)
- Extend `pki_setup.sh` to initialize a CRL with `openssl ca`
- Demonstrate revoking a client certificate: `openssl ca -revoke client.crt`
- Generate an updated CRL: `openssl ca -gencrl -out ca.crl`
- Configure the Python server to check the CRL on each connection
- Test: revoke `client-01` cert, confirm it's rejected even though it's otherwise valid

### 2. OCSP Stapling (Alternative to CRL)
- Set up a minimal OCSP responder using `openssl ocsp`
- Configure the server to staple the OCSP response
- Explain the trade-offs between CRL and OCSP stapling for an mTLS API context

### 3. Short-Lived Certificates with Auto-Renewal
- Modify the cert signing commands to issue certs valid for only 24 hours (`-days 1`)
- Write a `renew_client_cert.sh` script that:
  - Generates a fresh key and CSR
  - Signs it with the CA
  - Replaces the old cert and key files atomically (using a temp file + mv)
  - Can be run from a cron job or systemd timer
- Provide the cron expression to run renewal every 12 hours

### 4. Certificate Pinning on the Client
Write a `pinned_client.py` that:
- Loads the expected server certificate fingerprint (SHA-256) at startup
- After the TLS handshake, retrieves the server's presented cert via `ssl.SSLSocket.getpeercert(binary_form=True)`
- Computes its SHA-256 fingerprint and compares to the pinned value
- Aborts the connection with a clear error if the fingerprint doesn't match
- Include instructions for extracting the server cert fingerprint with openssl

### 5. Makefile / Shell Automation
Write a `Makefile` (or `setup.sh`) that wraps the full project lifecycle:

```
make pki       # Run pki_setup.sh — generate all certs
make server    # Start the FastAPI server in background
make test      # Run client_test.py and negative_tests.sh
make revoke    # Revoke client-01 and regenerate CRL
make renew     # Run renew_client_cert.sh
make clean     # Remove all generated pki/ files and __pycache__
```

Each target should print a clear status message and fail loudly on error (use `set -e`).

## Deliverables
- Updated `pki_setup.sh` with CRL initialization
- `ocsp_notes.md` explaining CRL vs. OCSP trade-offs
- `renew_client_cert.sh` with cron expression
- `pinned_client.py` with fingerprint extraction instructions
- `Makefile` covering all lifecycle targets
- A `README.md` tying all five phases together with a quickstart section

## Constraints
- All shell scripts must be POSIX-compatible (bash 4+)
- Makefile must work on Linux (Ubuntu/Debian) and macOS
- pinned_client.py must use only stdlib for fingerprinting (hashlib)
- Short-lived cert renewal must be atomic (no window where an empty/partial cert file exists)
