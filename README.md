# Hi, I'm Sergio

Software Engineer based in Spain — chemist transmuted into a backend engineer, focused on distributed systems, clean architecture, and agentic development workflows.

- **Day job:** Java Engineer in the Checkout Area at **eDreams ODIGEO**, designing and building Java, Google Guice, PostgreSQL, and Apache Kafka microservices to integrate Alternative Payment Methods (Revolut Pay, PayPal, Google Pay, Apple Pay).
- **Engineering focus:** SOLID principles, contract-first APIs (OpenAPI & Protobuf), event-driven systems, polyglot microservices, and full agentic development lifecycles.
- **Reach me:** [LinkedIn](https://www.linkedin.com/in/sergiorojoherrero)

---

## Featured Projects

### The Forge of Rivendell

A polyglot, contract-first microservices and microfrontend platform exploring Go, Rust, Swift, TypeScript, and WebAssembly with REST, gRPC, NATS JetStream (Transactional Outbox), Ed25519 JWKS auth, PostgreSQL, OpenBao, and OpenTelemetry observability.

Start with the architecture hub: **[`rivendell-forge-docs`](https://github.com/rojoherrero/rivendell-forge-docs)** *(ADRs, specs, OpenAPI/Protobuf contracts, Bruno test collections, and local Podman/Compose stack)*.

#### Backend Microservices

| Repository | Stack | Responsibility |
| --- | --- | --- |
| [`rivendell-forge-identity`](https://github.com/rojoherrero/rivendell-forge-identity) | Go | Authentication, Ed25519 JWT/JWKS issuance, revocable refresh tokens, RBAC, and identity lifecycle events |
| [`rivendell-forge-smiths`](https://github.com/rojoherrero/rivendell-forge-smiths) | Rust | Forge workforce management, smith profiles & specialties, stateless JWKS auth, and NATS event consumer |
| [`rivendell-forge-materials`](https://github.com/rojoherrero/rivendell-forge-materials) | Swift 6 | Scarce raw-material inventory ledger and atomic reservations (Hummingbird 2, gRPC, PostgreSQL, NATS JetStream) |
| [`rivendell-forge-commissions`](https://github.com/rojoherrero/rivendell-forge-commissions) | Go | Patron commission intake, quoting, atomic gRPC material reservation orchestration, and lifecycle tracking |

#### Microfrontends (Staff Console)

| Repository | Stack | Responsibility |
| --- | --- | --- |
| [`rivendell-forge-web`](https://github.com/rojoherrero/rivendell-forge-web) | React 19 · TypeScript | Host App Shell (`@module-federation/vite`, `forge_shell/*` SDK, WASM bridge, rootless Rust SWS container) |
| [`rivendell-forge-mf-workforce`](https://github.com/rojoherrero/rivendell-forge-mf-workforce) | React 19 · TypeScript | Workforce MFE remote (Forge Roster, Workbench, Steward Identity Directory) |
| [`rivendell-forge-mf-inventory`](https://github.com/rojoherrero/rivendell-forge-mf-inventory) | React 19 · TypeScript | Inventory MFE remote (Materials Vault) |
| [`rivendell-forge-mf-commerce`](https://github.com/rojoherrero/rivendell-forge-mf-commerce) | Go · WebAssembly *(planned)* | Commerce MFE remote (Commissions & Treasury/Billing) |

### Folio Pulse *(Work in Progress)*

A privacy-first, local-first **EUR-denominated** investment portfolio ecosystem for **European UCITS ETFs / ETCs** and **Cryptocurrencies**, refactored around a shared pure-Rust core (`folio-pulse-core`), a Linux desktop app, and a strictly **LAN-only bidirectional sync** engine (zero cloud, zero relay) designed to power a native Android companion app via UniFFI.

Start with the architecture hub: **[`folio-pulse-docs`](https://github.com/rojoherrero/folio-pulse-docs)** *(system architecture, LAN sync protocol v1 spec, Android companion spec, ADRs, and cross-repo roadmap)*.

| Repository / Crate | Stack | Responsibility |
| --- | --- | --- |
| [`folio-pulse`](https://github.com/rojoherrero/folio-pulse) · `folio-pulse-core` | Rust · SQLite · `rustls` | Pure-Rust, UI-free shared core (hexagonal/SOLID): EUR portfolio math, DCA calendars, CSV import/export, market-data providers, additive SQLite migrations, and mTLS 1.3 LAN sync engine |
| [`folio-pulse`](https://github.com/rojoherrero/folio-pulse) · `folio-pulse-desktop` | Rust · `egui` / `eframe` | Linux desktop app with background market-data worker, mDNS LAN discovery (`_foliopulse._tcp.local.`), **LAN Sync & Devices** QR pairing modal, and live SQLite UI refresh |
| [`folio-pulse`](https://github.com/rojoherrero/folio-pulse) · `folio-pulse-uniffi` | Rust · UniFFI *(planned)* | Coarse-grained FFI facade and Kotlin bindings exposing `folio-pulse-core` to Android (`cargo-ndk`) |
| `folio-pulse-android` | Kotlin · Jetpack Compose *(planned)* | Native Android companion app (portfolio views, quick buy, 1-click DCA, CameraX/ZXing QR pairing, `NsdManager` + `TRANSPORT_WIFI` LAN sync) |

- **Strictly LAN-only bidirectional sync:** `LanGuard` private-subnet enforcement (RFC 1918 / ULA / link-local, zero WAN/DNS), persistent Ed25519 device identity with pinned **mTLS 1.3** (`rustls` + `ring`), Hybrid Logical Clock (**HLC**) + UUIDv7 + tombstone deterministic merge engine, ephemeral 120s **QR pairing** with opt-in API key transfer, and peer revocation — verified with `cargo llvm-cov` (>85% core coverage) and `cargo-mutants` mutation testing.
- **Portfolio analytics & local-first market data:** Net Worth, Total Invested, Unrealized P&L (€ / %), Daily Change, Value vs. Cost Basis chart (`1M`–`ALL`), interactive Allocation donut, sortable Holdings & Transactions; ISIN resolution via **OpenFIGI**, European ETF/ETC data via **Eulerpool**, crypto data via **CoinGecko**, and local **SQLite** TTL-aware caching.
- **Workflow & DCA automation:** Drag-and-drop CSV import/export (European `,`/`;` & `DD/MM/YYYY` formats, custom column mapping, duplicate detection) and per-asset **DCA schedules** with weekend & European market-holiday rolling, 1-click logging, and chart buy markers.

---

## Other Projects

- **[`webp2png`](https://github.com/rojoherrero/webp2png)** *(Bash)* — Safe, deterministic CLI tool to convert `.webp` images to `.png` with pluggable decoder backends (`dwebp`, ImageMagick, `ffmpeg`) and an automated test suite.
- **[`rosario`](https://github.com/rojoherrero/rosario)** *(LuaLaTeX)* — Printable A4 and mobile bilingual (Spanish / Ecclesiastical Latin) Catholic devotional booklets using `gregoriotex`, `paracol`, and `biblatex`.

---

## Core Stack

- **Backend & Architecture:** Java, Go, Rust, Swift, Microservices, Google Guice, Spring Boot, REST, gRPC, Payment Integrations (APM)
- **Data, Messaging & Infra:** PostgreSQL, SQLite, Apache Kafka, NATS JetStream, Docker / Podman, Kubernetes, OpenTelemetry
- **Practices & Tooling:** Agentic Development Lifecycle, SOLID Principles, Contract-First Design, Git, Maven, Linux
