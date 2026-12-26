# Kamyar Honarmandi

**Independent macOS Software Developer & Founder of [ATHENA for macOS](https://www.linkedin.com/company/athena-for-macos/)**  
Building privacy-first, deterministic desktop software for Apple Silicon in **Swift** and **Rust**.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Kamyar%20Honarmandi-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/kamyarhonarmandi/)
[![ATHENA for macOS](https://img.shields.io/badge/ATHENA%20for%20macOS-Company%20Page-1E293B?style=flat-square&logo=apple&logoColor=white)](https://www.linkedin.com/company/athena-for-macos/)
[![Support & Privacy](https://img.shields.io/badge/Docs-Support%20%26%20Privacy-2563EB?style=flat-square)](https://kampatient.github.io/athena-support/)

---

## Featured Project — ATHENA: Digital Evidence Vault (`macOS · Upcoming Release`)

**ATHENA** is a local-first native macOS application engineered for Apple Silicon (`macOS 14+`) that compares contracts, amendments, spreadsheets, and invoices **100% on-device** — without uploading confidential client files to third-party cloud servers.

<p align="center">
  <img src="./assets/athena-architecture.png" alt="ATHENA for macOS — Local-First Native Swift and Rust Architecture Overview" width="100%" />
</p>

### Architectural Highlights
- **Native macOS Presentation & Sandbox:** Built with **SwiftUI + AppKit (`arm64`)** running strictly inside the macOS App Sandbox with security-scoped file workflows, **Touch ID / Biometric Lock**, **Vision OCR**, **PDFKit**, and **StoreKit 2** one-time licensing.
- **Deterministic Document Engine:** Pure in-memory ZIP/XML extraction for `.docx` and `.xlsx` (zero temporary plaintext files written to disk), exact multi-currency decimal arithmetic (`USD`, `EUR`, `GBP`, `TRY`, `CHF`, `CAD`, `AUD`), verbatim page citations, and fail-closed clause checks.
- **Rust Core & Cryptographic Integrity:** Bundled Rust core library via **C-ABI FFI** providing **SHA-256** content hashing, portable **Ed25519**-signed audit dossiers verifiable completely offline, **AES-256-GCM** Keychain-backed local encryption, and embedded **SQLite FTS5**.
- **Privacy by Design:** Zero telemetry, zero ads, no mandatory cloud backend, and no account wall.

> *Verification Scope:* ATHENA performs deterministic text, syntax, arithmetic, and citation verification for informational workflows. It is not legal, tax, or accounting advice.

---

## Engineering Principles

1. **Local-first by default** — Sensitive client documents belong on the user's own hardware, not on a third-party server.
2. **Deterministic before probabilistic** — Exact decimal math, verbatim source quotes, and reproducible hashes come before summaries.
3. **Fail-closed over silent failure** — Ambiguous dates, unreadable pages, and structural caveats surface explicitly for human review.
4. **Native macOS craftsmanship** — Respect platform ergonomics, sandbox boundaries, memory budgets, and user muscle memory.

---

## Technical Stack

| Layer | Technologies |
| :--- | :--- |
| **macOS Native** | Swift, SwiftUI, AppKit, PDFKit, Vision, LocalAuthentication, StoreKit 2, macOS App Sandbox |
| **Systems & Crypto** | Rust, C-ABI FFI, SHA-256, Ed25519, AES-256-GCM, macOS Keychain |
| **Data & Parsing** | Embedded SQLite (FTS5), Pure In-Memory ZIP/XML (`.docx`, `.xlsx`), CSV/TSV, RTF |
| **Quality & Tooling** | Xcode, XCTest / XCUITest, Cargo, Python, Git / GitHub |

---

## Connect

- **ATHENA on GitHub:** [@AthenaProjectPartners](https://github.com/AthenaProjectPartners)
- **Product Updates:** [ATHENA for macOS on LinkedIn](https://www.linkedin.com/company/athena-for-macos/)
- **Personal Profile:** [Kamyar Honarmandi on LinkedIn](https://www.linkedin.com/in/kamyarhonarmandi/)
- **Documentation & Privacy Policy:** [kampatient.github.io/athena-support](https://kampatient.github.io/athena-support/)
- **ATHENA Inquiries & Collaborations:** `athena.project.partners@gmail.com`
