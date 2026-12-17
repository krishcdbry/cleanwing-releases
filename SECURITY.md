# Security Policy

## Supported Versions

Cleanwing supports the latest signed release published in this repository:

| Version | Supported |
| ------- | --------- |
| 0.5.x   | Yes       |
| < 0.5.0 | No        |

## Verification

Every official Cleanwing release distributed here is:

- Signed with Developer ID Application (`Mohana Krishna Padda`, Team ID `F64K3AV394`) and notarized by Apple with the hardened runtime enabled.
- Verified with Sparkle 2 EdDSA signatures in `appcast.xml`.
- Published with SHA-256 checksums for both `.dmg` and `.zip` artifacts in the GitHub release notes.

You can verify a downloaded app locally with:

```bash
spctl --assess --type execute --verbose /Applications/Cleanwing.app
codesign --verify --deep --strict --verbose=2 /Applications/Cleanwing.app
```

## Reporting a Vulnerability

If you discover a security issue, unsafe deletion path, symlink traversal bug, or signing problem in Cleanwing:

1. **Do not** disclose exploit details publicly before a fix is available.
2. Report privately via [GitHub Security Advisories](https://github.com/krishcdbry/cleanwing-releases/security/advisories/new) or reach out via [krishcdbry.com](https://krishcdbry.com).
3. Include your macOS version, Cleanwing version (`cleanwing --version`), and clear reproduction steps.

We aim to acknowledge reports within 48 hours and ship a notarized fix as quickly as possible.
