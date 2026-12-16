# TLS Certificate Renewal Guide

A practical runbook for diagnosing and renewing TLS certificates across common hosting setups.

Start with [TLS certificate renewal and troubleshooting](TLS_CERTIFICATE_RENEWAL.md).

The guide covers:

- Checking the certificate clients receive on HTTPS, webmail, IMAP, and SMTP endpoints.
- Choosing between cPanel AutoSSL, Certbot, and DNS-validated ACME with acme.sh.
- Deploying renewed certificates and verifying trust, hostname coverage, and expiry.
- Troubleshooting Cloudflare DNS validation and stale credentials.

There is no single renewal command for every server. The correct steps depend on DNS control, the TLS termination point, and the hosting provider. The runbook separates these paths and uses example domains only.