# Security

Albus is pre-1.0, not audited, and not hardened against a compromised host.

The current technical boundary is summarized in [docs/specs.md](docs/specs.md).

## Threat Model

Albus protects TOTP secrets at rest. The primary threat is **offline decryption** of
vault and backup files by an attacker who has obtained the encrypted file.

### In scope

- crypto and key handling
- vault or backup parsing
- unintended secret exposure (memory, swap, core dumps)
- forensic metadata leakage (file sizes, revision history)

### Out of scope

- a compromised host while unlocked
- keylogging or screen capture
- third-party issuer weaknesses
- physical attacks (JTAG, RAM freezing, probe)

## Cryptographic Architecture

| Component | Algorithm |
|---|---|
| Key derivation | Argon2id (RFC 9106) |
| Key schedule | HKDF-SHA256 (domain-separated per file type) |
| AEAD | XChaCha20-Poly1305 (24-byte nonce) |
| Randomness | OS entropy (`getrandom`) |

Key derivation uses **supplemental secret material** via device binding
(DPAPI on Windows, Keychain on macOS, Secret Service on Linux) to add
a host-local factor to the Argon2 mixing.

## Hardening

- **Memory**: sensitive types implement `Zeroize` / `ZeroizeOnDrop`
- **Process** (Windows): WER heap snapshots and crash dumps disabled
- **Process** (Unix): core dump soft limit set to 0; `PR_SET_DUMPABLE` on Linux
- **File permissions**: owner-only access (0600 / icacls)
- **Symlink protection**: all vault paths checked for symlink components
- **Atomic writes**: `NamedTempFile` + `fsync` prevents partial writes
- **Size limits**: header ≤64 KiB, container ≤16 MiB, plaintext ≤8 MiB
- **Argon2 calibration**: auto-tunes memory toward ~250 ms target
- **Idle lock**: automatic vault locking after configurable timeout

## Reporting Vulnerabilities

Report suspected vulnerabilities privately to `ogber@proton.me`.

Encrypted reports using the maintainer's PGP key are preferred
(the key fingerprint is available from public keyservers).
