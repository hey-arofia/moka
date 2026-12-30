# Moka Architecture

**Status:** Foundational contract. This document fixes the boundaries that all future work implements. Concrete wire schemas, endpoint paths, and crypto-suite choices are defined as those parts are built and must stay inside these boundaries.

**Companion documents:** [`THREAT_MODEL.md`](THREAT_MODEL.md) defines what the relay and network observers can and cannot learn.

---

## 1. Non-Negotiable Invariants

1. **Zero PII.** No phone numbers, no email addresses, no global username directory.
2. **Blind relay.** `moka-server` is an untrusted, ephemeral message router. It holds zero permanent message history, zero contact lists, and zero social graph metadata.
3. **Local-first truth.** The client device's encrypted local database is the single source of truth. The UI renders exclusively from local state; networking is an asynchronous background sync loop.
4. **No-rewrite architecture.** All protocol, cryptography, state-machine, and storage logic lives in `moka-core`, compiled natively for mobile and desktop and to WebAssembly for browsers.

Every boundary below exists to keep those four invariants true.

---

## 2. System Overview

```text
  Flutter app (iOS / Android)            Web app (TypeScript + WASM)          moka-cli
              \                                    /                             /
               \                                  /                             /
       moka-ffi (UniFFI)                 moka-ffi (wasm-bindgen)               /
                 \                              /                            /
                  \                            /                            /
                   +---------->  moka-core  <-------------------------------+
                                     |
                          SQLCipher local database (on device)
                                     |
                              moka-protocol
                                     |
                          HTTPS / WSS (TLS 1.3)
                                     |
                                moka-server  -------- ephemeral queue (Redis / Postgres)
```

- `moka-core` is the only component that performs MLS operations, touches keys, reads or writes the local database, or runs the sync state machine.
- `moka-ffi` and the apps are presentation and platform adapters only.
- `moka-server` moves opaque bytes and can be replaced or self-hosted without changing the client core.

---

## 3. Repository Layout

| Path | Responsibility | Current state |
|------|----------------|-----------------------|
| `Cargo.toml` | Workspace root, shared package metadata, strict lints | Present |
| `assets/` | Master 1-bit SVG brand marks on a 24×24 grid | Present |
| `crates/moka-protocol` | Wire contract: opaque envelopes, mailbox identifiers, API request/response types, protocol version | Scaffold (`PROTOCOL_VERSION`) |
| `crates/moka-core` | Pure Rust engine: OpenMLS (RFC 9420), SQLCipher storage, identity and device keys, outbox and sync state machine, connection rituals, attachments, key-backup encryption | Scaffold |
| `crates/moka-server` | Stateless / ephemeral blind relay: Axum, WebSockets, ephemeral queue on Redis/Postgres | Scaffold |
| `crates/moka-cli` | Headless terminal client for end-to-end protocol verification | Scaffold |
| `crates/moka-ffi` | UniFFI bindings for Flutter/Swift/Kotlin and `wasm-bindgen` bindings for Web | Planned |
| `apps/mobile` | Flutter client for iOS and Android | Planned |
| `apps/web` | TypeScript + WASM web client | Planned |
| `docs/` | Architecture and threat model | Present |

---

## 4. Dependency Direction

```text
apps/mobile ─┐
apps/web ────┴─► moka-ffi ─► moka-core ─► moka-protocol
moka-cli ──────────────────► moka-core ─► moka-protocol
moka-server ─────────────────────────────► moka-protocol
```

Rules:

- `moka-protocol` depends on nothing else in the workspace. It contains data types and constants only: no MLS state, no storage, no networking, no I/O.
- `moka-core` depends on `moka-protocol`. It never depends on an app, FFI layer, or server crate.
- `moka-server` depends on `moka-protocol` only. It never depends on `moka-core`, because it must not perform or know about MLS operations.
- Apps and FFI layers never implement cryptography, protocol logic, persistence, or sync logic of their own.

---

## 5. Runtime Components

### 5.1 Client core (`moka-core`)

- **Identity.** Generated locally during onboarding in under 50 ms. No server registration, no phone number, no email address, no global username.
- **Messaging.** MLS (RFC 9420) via OpenMLS. Group creation, key packages, commits, application messages, and epoch state are handled only here.
- **Storage.** A SQLCipher-encrypted local database is the single source of truth. The UI observes local state; the sync loop is the only writer driven by the network.
- **Outbox and sync state machine.** All network activity is expressed as durable local state transitions. Sending writes to the local database and outbox first; delivery is retried asynchronously and never blocks rendering.
- **Saved Messages.** An encrypted personal scratchpad stored in the same local-first model and synced across the user's linked devices.
- **Attachments and voice notes.** Encrypted on-device before they leave it. The relay never receives plaintext media.
- **Key backup.** The backup is encrypted on-device. The PIN protects access to the backup key and is never transmitted. The encrypted blob may be stored in iCloud Drive / Google Drive; it never passes through `moka-server`. A 12-word recovery phrase can be viewed on demand in Settings.

### 5.2 Blind relay (`moka-server`)

- Terminates TLS and speaks HTTPS and WebSockets via Axum.
- Routes opaque envelopes by ephemeral routing mailbox ID.
- Holds each envelope in an ephemeral queue (Redis/Postgres) only until it is collected or its TTL expires, then deletes it.
- Keeps no accounts, no directory, no contact lists, no permanent message history, and no plaintext.
- Cannot read, parse, or validate MLS ciphertext and holds no keys.
- May be self-hosted. A hostile relay can affect availability and metadata, never confidentiality or authenticity.

### 5.3 Bindings and applications (planned)

- `moka-ffi` exposes `moka-core` through UniFFI for Flutter/Swift/Kotlin and through `wasm-bindgen` for the Web. It contains no business logic.
- `apps/mobile` (Flutter) and `apps/web` (TypeScript + WASM) implement the three-screen "Stark Calm" interface and render exclusively from local state exposed by the core.

---

## 6. Wire Contract (Normative Boundaries)

These rules bind `moka-protocol`, `moka-core`, and `moka-server` for every future schema. Exact encodings are introduced with the protocol implementation; they may refine, but never widen, this surface.

- **W1 — Encrypted transport.** Production traffic uses HTTPS and WSS over TLS. Cleartext HTTP is not exposed publicly.
- **W2 — Minimal relay-visible envelope surface.** The cleartext part of an envelope that the relay may read is limited to:
  1. the ephemeral routing mailbox ID,
  2. the opaque ciphertext bytes,
  3. relay-side expiry information needed for TTL enforcement.

  Nothing else. Sender identity, recipient identity, MLS group IDs, content type, and creation time must be inside the MLS ciphertext.
- **W3 — Relay blindness.** The relay never parses ciphertext or application payloads, performs no MLS operations, and holds no keys.
- **W4 — Ephemeral, unlinkable mailboxes.** Mailbox IDs are short-lived routing handles with a bounded TTL. They are not identities, are not derived from a phone number, email address, username, or identity key, and are rotated rather than reused as long-term addresses.
- **W5 — No accounts, no directory.** There is no registration endpoint, no lookup-by-identifier endpoint, and no server-side user, contact, or group table.
- **W6 — Ephemerality.** Each envelope is deleted after collection or TTL expiry. No permanent message history, contact list, or social graph is stored server-side.
- **W7 — Creation time stays secret.** Creation timestamps travel only inside the encrypted application payload. The relay sees arrival time only.
- **W8 — Opaque media.** Attachments and voice notes are encrypted before upload; only ciphertext is ever visible to the relay or any storage layer.
- **W9 — Versioned protocol.** `moka-protocol` owns the protocol version constant (`PROTOCOL_VERSION`). A breaking wire change increments it.

---

## 7. Human Connection Rituals (Product Contract)

Moka replaces phone numbers, emails, and usernames with three connection rituals. None of them creates a server-side identity or directory entry. All of them are expiring and single-use.

1. **Magic invite link.** A link the user shares through any channel. It expires and is single-use; it bootstraps a connection, it is not an address or identity.
2. **3-word pairing code.** A short-lived code exchanged between two people to bootstrap a connection. It is not a username and is not registered anywhere.
3. **QR code.** Shown on the user's QR card and scanned in person to connect and verify. The subtle verified badge appears only after an in-person or QR verification.

The exact token formats, lifetimes, and binding to the MLS key-package exchange are fixed when the connection protocol and core are implemented. They must preserve two properties: an invite or code is useless after expiry or first use, and possession of a code alone never reveals the user's long-term identity key to the relay.

---

## 8. Storage and Key Boundaries

- The local database is encrypted with SQLCipher. Its database key is held in platform secure storage (Keychain, Keystore, or a platform-wrapped WebCrypto key) and is never sent to the relay.
- The UI reads only from local state. Network results are written to the local database transactionally and then observed by the UI.
- The 6-digit PIN and the 12-word recovery phrase never leave the device in plaintext.
- The automatic key backup is encrypted on-device before reaching iCloud Drive / Google Drive.
- The relay stores only ephemeral opaque envelopes and the minimum routing state needed to deliver or expire them.

---

## 9. Engineering Conventions

- **Strict lints.** Workspace lints deny `clippy::all` and forbid `unsafe_code` in every workspace crate, including `moka-protocol` and `moka-core`.
- **No comments in source code.** Code carries no line, block, or doc comments. Intent is expressed through precise names, small functions, and types; design rationale lives in `docs/`.
- **No secrets in logs.** Relay logs never contain payload bytes, full mailbox IDs beyond what routing strictly requires, or IP addresses beyond short-lived operational needs.
- **Contract changes update docs.** Any change to relay-visible data updates `docs/THREAT_MODEL.md` and this document before merge.

---

## 10. Current Status

Present and verified:

- Git repository on branch `main` with `origin` configured.
- Cargo workspace with `moka-protocol`, `moka-core`, `moka-server`, and `moka-cli`; `cargo check --workspace` succeeds.
- Workspace lints active: `clippy::all` denied and `unsafe_code` forbidden workspace-wide, including `moka-protocol` and `moka-core`.
- Master 1-bit SVG assets vectorized from the project's monogram, on a 24×24 grid with horizontal symmetry about `x = 12` verified directly on the path data.
- `docs/THREAT_MODEL.md` and this architecture contract.

Not yet started: protocol schemas, MLS integration, SQLCipher storage, sync state machine, relay implementation, FFI bindings, mobile and web apps.
