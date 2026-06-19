# cert-revocation-checker

Python CLI tool for checking X.509 certificate revocation status via OCSP and CRL.

## Planned features

- Retrieve a certificate from a remote TLS host or load it from a file
- Extract OCSP and CRL endpoints from certificate extensions
- Check revocation status via OCSP
- Fall back to CRL checks when needed
- Display a concise human-readable report

## Status

Work in progress.
