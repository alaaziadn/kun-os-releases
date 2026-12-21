# KUN OS Releases

Official signed binary releases for the **KUN OS Ecosystem** (zero source code — Android APKs and Linux x64 packages only).

## Security Hardening

Release binaries are built with:
- **Dart AOT obfuscation & split debug info** (`--obfuscate --split-debug-info`)
- **R8 Full Mode & resource shrinking** (`isMinifyEnabled` + `isShrinkResources`)
- **Official production signing** (APK Signature Scheme v2/v3)
- **Architecture-split APKs** (`arm64-v8a` primary + `armeabi-v7a`)
- **Stripped Linux x64 executables** (`strip`)

## Verify Download Integrity

Before installing any release asset, verify its SHA-256 checksum against `SHA256SUMS.txt`:

```bash
# Verify a single file (Linux / macOS)
grep "your-app.apk" SHA256SUMS.txt | sha256sum -c -

# Verify a single file (Windows PowerShell)
Get-FileHash .\your-app.apk -Algorithm SHA256
```

Always download binaries directly from this repository's official Releases page.

## Reporting Security Issues

Please see [SECURITY.md](SECURITY.md) for responsible disclosure instructions.
