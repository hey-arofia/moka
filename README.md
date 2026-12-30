<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/moka-mark-white.svg">
    <img src="assets/moka-mark-black.svg" width="72" height="72" alt="Moka">
  </picture>
</p>

<h1 align="center">Moka</h1>

<p align="center"><strong>Just between us.</strong></p>

<p align="center">Open-source, zero-knowledge, end-to-end encrypted messaging for everyone.</p>

---

## Why Moka

Most private messengers either demand a phone number or email address, creating a permanent identity graph, or expose raw cryptographic jargon — public keys, seed phrases, server URLs — that intimidates casual users.

Moka pairs RFC 9420 Messaging Layer Security (MLS) with human-first connection rituals (expiring magic links, 3-word pairing codes, QR scans) and a distraction-free monochrome interface.

## Non-Negotiable Invariants

1. **Zero PII.** No phone numbers, no email addresses, no global username directory.
2. **Blind relay.** The server is an untrusted, ephemeral router with zero permanent message history, zero contact lists, and zero social graph metadata.
3. **Local-first truth.** The encrypted local database on the client device is the single source of truth. The UI renders only from local state; networking is an asynchronous background sync loop.
4. **No-rewrite architecture.** Protocol, cryptography, state-machine, and storage logic live in one shared Rust core (`moka-core`), compiled natively for mobile and desktop and to WebAssembly for browsers.

## Status

Early development. This repository currently contains the compiling workspace scaffold, the master brand marks, and the architecture and threat-model contracts. Messaging is not implemented yet.

## Repository Layout

```text
moka/
├── Cargo.toml                  # Workspace root
├── assets/                     # Master 1-bit SVG brand marks (24×24 grid)
│   ├── moka-mark-black.svg
│   ├── moka-mark-white.svg
│   └── moka-icon-dark.svg
├── crates/
│   ├── moka-protocol/          # Wire contract: opaque envelopes, API types, protocol version
│   ├── moka-core/              # Pure Rust engine: OpenMLS, SQLCipher, outbox/sync state machine
│   ├── moka-server/            # Ephemeral blind relay (Axum + WebSockets + Redis/Postgres queue)
│   ├── moka-cli/               # Headless terminal client for protocol verification
│   └── moka-ffi/               # UniFFI (Flutter/Swift/Kotlin) and wasm-bindgen (Web) bindings — planned
├── apps/
│   ├── mobile/                 # Flutter client (iOS & Android) — planned
│   └── web/                    # TypeScript + WASM web client — planned
└── docs/
    ├── ARCHITECTURE.md
    └── THREAT_MODEL.md
```

## Documentation

- [Architecture](docs/ARCHITECTURE.md) — components, dependency direction, and the normative wire, storage, and connection-ritual boundaries.
- [Threat Model](docs/THREAT_MODEL.md) — exactly what the relay and network observers can and cannot observe, plus residual metadata leakage.

## Brand Assets

| File | Use |
|------|-----|
| `assets/moka-mark-black.svg` | 1-bit black mark, transparent background, for light surfaces |
| `assets/moka-mark-white.svg` | 1-bit white mark, transparent background, for dark surfaces |
| `assets/moka-icon-dark.svg` | Pure black app icon tile with the white mark |

All three are vectorized from the project's master monogram, sit on a 24×24 grid, use only `#000000` and `#FFFFFF`, and are horizontally symmetric about `x = 12`. The two mark files carry no background rectangle, so they composite cleanly onto any surface.

## Development

```sh
cargo check --workspace
cargo clippy --workspace --all-targets
cargo fmt --all --check
```

Requirements: Rust 1.85 or newer (edition 2024, Cargo resolver 3).

## Engineering Conventions

- `clippy::all` is denied workspace-wide.
- `unsafe_code` is forbidden workspace-wide, including in `moka-protocol` and `moka-core`.
- Source code carries no comments; rationale and contracts live in `docs/`.
