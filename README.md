# Hi, I'm Sergio Rojo Herrero

Software Engineer based in Spain — chemist transmuted into a backend engineer, focused on distributed systems, clean architecture, and agentic development workflows.

- **Day job:** Java Engineer in the Checkout Area at **eDreams ODIGEO**, building Java, Google Guice, PostgreSQL, and Apache Kafka microservices to integrate Alternative Payment Methods (Revolut Pay, PayPal, Google Pay, Apple Pay).
- **Engineering focus:** SOLID principles, contract-first APIs (OpenAPI & Protobuf), event-driven systems, polyglot microservices, and full agentic development lifecycles.
- **Reach me:** [LinkedIn](https://www.linkedin.com/in/sergiorojoherrero)

---

## Featured Project — The Forge of Rivendell

A polyglot, contract-first microservices and microfrontend platform exploring Go, Rust, Swift, TypeScript, and WebAssembly with REST, gRPC, NATS JetStream (Transactional Outbox), Ed25519 JWKS auth, PostgreSQL, OpenBao, and OpenTelemetry observability.

Start with the architecture hub: **[`rivendell-forge-docs`](https://github.com/rojoherrero/rivendell-forge-docs)** *(ADRs, specs, OpenAPI/Protobuf contracts, Bruno test collections, and local Podman/Compose stack)*.

### Backend Microservices

| Repository | Stack | Responsibility |
| --- | --- | --- |
| [`rivendell-forge-identity`](https://github.com/rojoherrero/rivendell-forge-identity) | Go | Authentication, Ed25519 JWT/JWKS issuance, revocable refresh tokens, RBAC, and identity lifecycle events |
| [`rivendell-forge-smiths`](https://github.com/rojoherrero/rivendell-forge-smiths) | Rust | Forge workforce management, smith profiles & specialties, stateless JWKS auth, and NATS event consumer |
| [`rivendell-forge-materials`](https://github.com/rojoherrero/rivendell-forge-materials) | Swift 6 | Scarce raw-material inventory ledger and atomic reservations (Hummingbird 2, gRPC, PostgreSQL, NATS JetStream) |
| [`rivendell-forge-commissions`](https://github.com/rojoherrero/rivendell-forge-commissions) | Go | Patron commission intake, quoting, atomic gRPC material reservation orchestration, and lifecycle tracking |

### Microfrontends (Staff Console)

| Repository | Stack | Responsibility |
| --- | --- | --- |
| [`rivendell-forge-web`](https://github.com/rojoherrero/rivendell-forge-web) | React 19 · TypeScript | Host App Shell (`@module-federation/vite`, `forge_shell/*` SDK, WASM bridge, rootless Rust SWS container) |
| [`rivendell-forge-mf-workforce`](https://github.com/rojoherrero/rivendell-forge-mf-workforce) | React 19 · TypeScript | Workforce MFE remote (Forge Roster, Workbench, Steward Identity Directory) |
| [`rivendell-forge-mf-inventory`](https://github.com/rojoherrero/rivendell-forge-mf-inventory) | React 19 · TypeScript | Inventory MFE remote (Materials Vault) |
| [`rivendell-forge-mf-commerce`](https://github.com/rojoherrero/rivendell-forge-mf-commerce) | Go · WebAssembly *(planned)* | Commerce MFE remote (Commissions & Treasury/Billing) |

---

## Other Projects

- **[`webp2png`](https://github.com/rojoherrero/webp2png)** *(Bash)* — Safe, deterministic CLI tool to convert `.webp` images to `.png` with pluggable decoder backends (`dwebp`, ImageMagick, `ffmpeg`) and an automated test suite.
- **[`rosario`](https://github.com/rojoherrero/rosario)** *(LuaLaTeX)* — Printable A4 and mobile bilingual (Spanish / Ecclesiastical Latin) Catholic devotional booklets using `gregoriotex`, `paracol`, and `biblatex`.

---

## Core Stack

- **Backend & Architecture:** Java, Go, Rust, Swift, Microservices, Google Guice, Spring Boot, REST, gRPC, Payment Integrations (APM)
- **Data, Messaging & Infra:** PostgreSQL, Apache Kafka, NATS JetStream, Docker / Podman, Kubernetes, OpenTelemetry
- **Practices & Tooling:** Agentic Development Lifecycle, SOLID Principles, Contract-First Design, Git, Maven, Linux
