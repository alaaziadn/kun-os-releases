# Security Policy

## Scope

This repository hosts **compiled, signed release binaries only** for the KUN OS Ecosystem. It contains no application source code, signing keys, or debug symbols.

## Supported Releases

Only the latest stable release tag (currently `v5.0.0`) receives security updates and verified checksums.

## Reporting a Vulnerability

If you discover a security issue in any KUN OS release binary (for example, an exposed credential, signature anomaly, or insecure endpoint), please **do not** disclose it in a public GitHub Issue.

Instead, report it privately via **GitHub Security Advisories**:
- Open a private report under this repository's **Security → Advisories** tab.

Please include:
1. Affected app filename and release tag (e.g., `app.apk`, `v5.0.0`).
2. Steps to reproduce or evidence of the issue.
3. Suggested impact or remediation (optional).

## Verification

All official release assets are listed in `SHA256SUMS.txt` alongside each release. If a downloaded file's checksum does not match, do not install it.
