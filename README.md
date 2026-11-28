# Cryptographic Security Analysis of File Encryption Standards

Hands-on binary forensic evaluation of four password-protected file formats containing identical PDF payloads, demonstrating why real-world offline crack resistance depends on the Key Derivation Function (KDF) and authentication architecture—not just the bulk cipher.

## Live Interactive Reports

* **[The 4-Phase Cryptographic Verification Architecture](https://aky-doom.github.io/file-encryption-forensics/4_Phase_Cryptographic_Verification_Architecture.html)** — Architectural breakdown of Metadata Extraction, KDF & Verification Shortcuts, Collision Proof, and Bulk Decryption.
* **[Encryption Vulnerability Comparison Report](https://aky-doom.github.io/file-encryption-forensics/Encryption_Comparison_Report.html)** — Binary offset extraction and side-by-side security benchmark across all four formats.

## Benchmark Summary (Single RTX 4090)

| Property | PDF (RC4-128, Rev 3) | Adobe PDF (AES-128, Rev 4) | WinZip (AES-256, AE-2) | RAR5 (AES-256, Encrypted Headers) |
| :--- | :--- | :--- | :--- | :--- |
| **Bulk Cipher** | RC4-128 (Broken) | AES-128-CBC | AES-256-CTR | AES-256 |
| **KDF Algorithm** | MD5 | MD5 | PBKDF2-HMAC-SHA1 | PBKDF2-HMAC-SHA256 |
| **KDF Rounds** | ~50 | ~50 | 1,000 | 32,768 |
| **Verification Shortcut** | Plaintext 32-byte `/U` | Plaintext 32-byte `/U` | Plaintext 2-byte PVV | None (Full AEAD) |
| **Metadata Exposed** | Yes (`/U`, `/O`, `/ID`) | Yes (`/U`, `/O`, `/ID`) | Yes (Salt, PVV, Filenames) | No (Encrypted Headers) |
| **Est. GPU Speed** | ~200M pw/s | ~200M pw/s | ~1M pw/s | ~30–50K pw/s |
| **Relative Resistance** | 1× (Baseline) | 1× (No gain over RC4) | ~200× | ~4,000–6,000× |

## Key Takeaway

Upgrading a bulk cipher without upgrading the KDF provides zero additional offline resistance. Adobe PDF Revision 4 replaces RC4 with AES-128-CBC, yet retains the same ~50-round MD5 KDF and exposed plaintext `/U` and `/O` hashes—allowing offline auditing tools to test candidates at identical speeds (~200M pw/s) without ever invoking AES decryption.
