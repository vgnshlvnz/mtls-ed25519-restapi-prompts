# Phase 1: PKI Setup — Prompt

## Context
You are a security engineer setting up a Public Key Infrastructure (PKI) for mutual TLS (mTLS) authentication using ED25519 elliptic curve keys. This PKI will serve as the trust anchor for a REST API server and its clients.

## Task
Generate a complete PKI setup using ED25519 keys. Produce all commands, file outputs, and verification steps needed.

## Requirements

### 1. Certificate Authority (CA)
- Generate an ED25519 CA private key
- Create a self-signed CA certificate (validity: 10 years)
- Include meaningful Subject fields: CN=mTLS-CA, O=Lab, C=MY

### 2. Server Certificate
- Generate an ED25519 server private key
- Create a Certificate Signing Request (CSR) with CN=server, O=Lab, C=MY
- Add a Subject Alternative Name (SAN): DNS:localhost, IP:127.0.0.1
- Sign the CSR with the CA key (validity: 1 year)

### 3. Client Certificate
- Generate an ED25519 client private key
- Create a CSR with CN=client-01, O=Lab, C=MY
- Sign the CSR with the CA key (validity: 1 year)

### 4. Verification
- Verify the server cert chain against the CA cert
- Verify the client cert chain against the CA cert
- Display the cert contents (subject, issuer, validity, public key algorithm)

## Deliverables
- All `openssl` commands with explanations
- Directory structure for storing certs and keys (e.g., pki/ca/, pki/server/, pki/client/)
- A shell script (`pki_setup.sh`) that automates the full process end-to-end
- Sample output of `openssl verify` for both server and client certs

## Constraints
- Use `openssl` CLI (version 3.x preferred)
- Do NOT use RSA or ECDSA — ED25519 only
- Keys must be unencrypted (no passphrase) for automation purposes
- All certs must be PEM format
