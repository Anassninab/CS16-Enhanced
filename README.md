# Counter-Strike 1.6 Enhanced

Standalone **Counter-Strike 1.6 Enhanced** client packaged as a single cryptographically verified executable with built-in automatic delta updates.

## Download & Play

1. Open the [Latest Release](https://github.com/Anassninab/CS16-Enhanced/releases/latest).
2. Download **`CS16-Enhanced.exe`** (the only file you need).
3. Run `CS16-Enhanced.exe`, choose your install folder, and click **Install & Play**.

## Security & Auto-Update Architecture

- **Ed25519 Signed Verification**: Every offline installer payload and online update manifest is signed with an Ed25519 private key and verified against the hardcoded public key inside `CS16-Enhanced.exe`.
- **SHA-256 Integrity**: Every archive pack and all `6,625` extracted files are SHA-256 verified during install, repair, and pre-launch checks.
- **Single-Asset Delta Updates**: Subsequent updates fetch only changed byte-ranges via HTTPS (`rustls` + WebPKI TLS) directly from `CS16-Enhanced.exe` on GitHub Releases while keeping your personal `config.cfg` and custom UI settings intact.
