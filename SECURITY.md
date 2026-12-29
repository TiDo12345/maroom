# Security policy

## Supported versions

Only the [latest release](https://github.com/TiDo12345/maroom/releases/latest) receives fixes.

## Reporting a vulnerability

Please do not open a public issue for a security problem. Use
[**Security > Report a vulnerability**](https://github.com/TiDo12345/maroom/security/advisories/new)
(GitHub private vulnerability reporting) instead. You will get an answer there.

## Verifying a download

- `Maroom-Setup.exe.sha256` next to the setup holds its SHA-256 checksum.
- Releases built after version 2.14 carry a build provenance attestation. It proves that the file was
  built by this repository's release workflow:
  `gh attestation verify Maroom-Setup.exe --repo TiDo12345/maroom`
