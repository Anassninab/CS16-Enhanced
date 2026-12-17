# Counter-Strike 1.6: Rust Survival

Standalone **Counter-Strike 1.6: Rust Survival** client packaged as a single cryptographically verified executable with automatic delta updates.

## Download

1. Go to the [Latest Release](https://github.com/Anassninab/CS16-Rust-Survival/releases/latest).
2. Download **`CS16-Rust-Survival.exe`** (single all-in-one installer & auto-updating launcher).
3. Run `CS16-Rust-Survival.exe`, choose your install folder, and click **Install & Play**.

## Security & Auto-Update Design

- **Ed25519 Signed Manifests**: Both the embedded offline installer payload and every online update `manifest.json` are verified against a compile-time hardcoded Ed25519 public key (`manifest.sig`). Unsigned or modified updates are rejected.
- **Per-File & Per-Pack SHA-256 Verification**: Every archive pack and every extracted game file (`6,625` files) is hashed and verified during installation, updates, repair, and pre-launch checks on critical binaries.
- **Hardened HTTPS (TLS 1.2/1.3)**: Updates fetch exclusively over verified HTTPS (`rustls` + WebPKI roots) with a strict GitHub / GitHub Releases CDN host allowlist across all HTTP redirects.
- **Path Traversal Protection**: All archive entries are sanitized to reject `..`, drive prefixes, symlinks, and reserved Windows device names.
- **Fast Delta Updates**: Updates download only the modified `.tar.zst` category packs (preserving personal `config.cfg` and custom UI settings), and launcher updates atomically self-swap on restart.
