<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/hero-light.svg">
  <img alt="Harvey Jenkins — Systems and security engineering: fail-closed infrastructure" src="assets/hero-light.svg" width="100%">
</picture>

Systems and security engineer based in the **United Kingdom**, building fail-closed infrastructure across **Python, Rust, and TypeScript**—focused on AI agent security boundaries, cryptographic edge services, and deterministic low-level systems.

---

## Featured Open-Source Code

Every repository below is MIT-licensed, documented with its threat model or invariants, and verified in GitHub Actions CI.

### AI Security & Defensive Tooling (Python)

| Repository | What it solves | Verification |
|---|---|---|
| [**mcp-secret-broker**](https://github.com/harveyjenkins03-coder/mcp-secret-broker) | Lets AI agents call authenticated APIs without ever seeing raw keys—short-lived leases, signed state, reply redaction, and Windows DPAPI storage | 76 tests · CI |
| [**scope-guard**](https://github.com/harveyjenkins03-coder/scope-guard) | Fail-closed target scope evaluator for authorised security testing, hardened against URL parsing, IPv6/CIDR, and host-confusion bypasses | Per-bypass-class suite · CI |
| [**agent-workflow**](https://github.com/harveyjenkins03-coder/agent-workflow) | Zero-dependency replayable agent plans, trust-gated SQLite FTS5 memory with prompt-injection screening, and execution profile gates | 131 tests · stdlib only · CI |
| [**portfolio-shield**](https://github.com/harveyjenkins03-coder/portfolio-shield) | Scans every object in git history for leaked secrets and private identifiers, with pre-commit and pre-push enforcement hooks | Full object-graph scanner · CI |

### Edge Security & WebCrypto (TypeScript)

| Repository | What it solves | Verification |
|---|---|---|
| [**edge-trust-kit**](https://github.com/harveyjenkins03-coder/edge-trust-kit) | Zero-runtime-dependency TypeScript primitives for Cloudflare Workers & WebCrypto: Ed25519-signed feeds with pinned-key preflight and monotonic last-known-good KV guards, plus cookie-free bot/Fetch-Metadata request classification and HTTPS-only redirect policies | 20 tests · strict TS 5.9 · CI |

### Deterministic Systems & IPC (Rust)

| Repository | What it solves | Verification |
|---|---|---|
| [**det-sim-core**](https://github.com/harveyjenkins03-coder/det-sim-core) | Zero-dependency `#![forbid(unsafe_code)]` deterministic simulation primitives: Q32.32 fixed-point math (`i128` widening, integer Newton-Raphson `sqrt`), PCG32 PRNG, pure-Rust FIPS 180-4 SHA-256 state digests, rollback snapshot ring, and exact-tick replay desync detection | Cross-OS golden SHA-256 · Linux & Windows CI |
| [**shm-ring-ipc**](https://github.com/harveyjenkins03-coder/shm-ring-ipc) | Lock-free, seqlock-protected shared-memory ring buffer IPC eliminating torn reads via per-slot atomic generation counters, IEEE CRC-32 frame integrity checks, fail-closed header validation, and explicit consumer lag recovery | 25k-frame concurrent stress test & OS shmem · Linux & Windows CI |

---

## Architecture Case Studies & Benchmarks

For private systems whose source code is not public, dated design notes, threat models, and hardware benchmarks live in [**architecture-notes**](https://github.com/harveyjenkins03-coder/architecture-notes):

- **Local-first AI workstation ([`aegis-workstation`](https://github.com/harveyjenkins03-coder/architecture-notes/blob/main/aegis-workstation/README.md)):** Loopback-only FastAPI + `llama.cpp` Vulkan control plane, Argon2id/AES-256-GCM vault, hash-pinned offline wheelhouse supply chain, staged self-updates with automatic rollback (443 tests).
- **Deterministic 60 Hz Rust simulation ([`deterministic-rust-engine`](https://github.com/harveyjenkins03-coder/architecture-notes/blob/main/deterministic-rust-engine/README.md)):** Unified authoritative server loop, client prediction & reconciliation, 361–372 µs p99 tick at 100 entities, bit-identical Windows/Linux state dumps, and 16 fuzz targets.
- **Desktop control hub ([`tauri-desktop-hub`](https://github.com/harveyjenkins03-coder/architecture-notes/blob/main/tauri-desktop-hub/README.md)):** Read-first Rust, Tauri 2, and Svelte 5 tray app (7.9 MB private memory) with one audited write path.
- **Security automation & hardware lab ([`pentest-pipeline`](https://github.com/harveyjenkins03-coder/architecture-notes/blob/main/pentest-pipeline/README.md), [`lab-benchmarks`](https://github.com/harveyjenkins03-coder/architecture-notes/blob/main/lab-benchmarks/README.md)):** Safety controls, post-mortems, and dated local vs. cloud GPU benchmarks—including failed runs.

---

## How I Engineer

- **Fail-closed by default:** Unpinned keys, missing isolation gates, out-of-scope targets, or corrupt headers refuse execution rather than silently degrading.
- **Verifiable boundaries:** Every claimed invariant is backed by automated tests, strict static analysis (`clippy -D warnings`, strict TypeScript, `ruff`/`pytest`), and cross-OS CI where determinism matters.
- **Honest measurement:** Benchmarks carry dates and hardware specs; tools state clearly what they do *not* protect against.
- **Responsible security work:** Defensive architecture, threat models, and lab-only testing under explicit authorisation. No exploit payloads, targets, or private findings are ever published.

---

**Open to roles in AI Security, Security Engineering, Systems / Backend, and Edge Infrastructure (UK / Remote).**  
[harveyjenkins03@gmail.com](mailto:harveyjenkins03@gmail.com) · [LinkedIn](https://www.linkedin.com/in/harvey-jenkins-b680a6185/)
