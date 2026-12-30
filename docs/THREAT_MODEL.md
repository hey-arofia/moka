# Moka Threat Model

**Status:** Foundational baseline. This document is normative for the relay wire contract, the client core, and every future server endpoint. If an implementation detail would give the relay more visibility than described here, the design must change or this document must change first.

**Slogan:** "Just between us."

---

## 1. Purpose

Moka is an open-source, zero-knowledge, end-to-end encrypted (E2EE) messenger built on RFC 9420 Messaging Layer Security (MLS). It is designed for people who are not cryptographers: there is no account, no phone number, no email address, and no global directory.

The relay server is an untrusted, ephemeral router. This document states precisely what that relay, and any observer on the network path, **can** observe and what it **cannot** observe.

---

## 2. Security Objectives

| # | Objective | Architectural consequence |
|---|-----------|---------------------------|
| O1 | **Zero PII.** No phone numbers, no email addresses, no global username directory. | No registration endpoint, no account database, no directory to breach. Identity keys are generated on the device. |
| O2 | **Blind relay.** The server holds zero permanent message history, zero contact lists, and zero social graph metadata. | The relay only routes opaque envelopes through ephemeral mailboxes with a bounded lifetime. |
| O3 | **Local-first truth.** The client device's encrypted local database is the single source of truth. | The UI renders only from local state; all networking is an asynchronous background sync loop. |
| O4 | **No-rewrite core.** Protocol, cryptography, state-machine, and storage logic live in one Rust core. | The relay cannot become a second source of truth, and clients cannot diverge in security behaviour. |

---

## 3. Assets

| Asset | Where it lives | Who may see it |
|-------|----------------|----------------|
| Message plaintext, attachments, voice notes, reactions, replies, edits, deletions | Encrypted local databases of the conversation participants | Only the conversation participants |
| Identity private keys, device keys, MLS group secrets | User's devices; optionally an encrypted backup blob in the user's own cloud drive | Only the user's devices |
| Recovery phrase | Shown on-device only; never transmitted | Only the user |
| 6-digit PIN | Device memory / platform secure storage | Only the user's device |
| Contact list, social graph, group roster | Encrypted local database | Only the user's devices (group roster: the group's members) |
| Local message history | SQLCipher-encrypted local database | Only the user's device |
| Message creation timestamps | Inside MLS ciphertext | Only the conversation participants |
| Routing mailbox IDs, ciphertext sizes, connection IPs and timing | Relay server and network path | Relay operator and network observers (see Section 5) |

---

## 4. Principals and Trust Boundaries

| Principal | Trust level | Notes |
|-----------|-------------|-------|
| **Client device** | Trusted today | Endpoint compromise (malware, rooted OS, keyloggers, screen capture) is out of scope; see Section 9. |
| **Relay server (`moka-server`)** | Untrusted | Modelled as honest-but-curious **and** actively malicious. It may log, retain, correlate, drop, delay, reorder, replay, or selectively deny envelopes. It must not be able to read or forge content. |
| **Network observer** (ISP, Wi-Fi operator, backbone) | Untrusted | Sees connection metadata and ciphertext byte lengths; cannot read MLS ciphertext. |
| **Conversation participants** | Trusted with what is shared with them | They can screenshot, forward, or disclose messages they received. |
| **Cloud backup provider** (iCloud Drive / Google Drive) | Untrusted | Stores only a client-side-encrypted key backup blob. |
| **Identity providers (phone, email, social login)** | Not used | Moka has no relationship with any of them. |

There is no Moka account service, no registration database, and no global username directory.

---

## 5. What the Relay Can Observe

The relay necessarily sees the following. This list is exhaustive by contract; anything not on it must stay hidden.

1. **IP address and connection metadata.** Source IP address, TCP source port, TLS session metadata, connection open and close times, connection duration, WebSocket ping/pong traffic, and close codes. This applies to every connection, including clients that are only polling.
2. **Encrypted payload byte length.** The exact size of every envelope, and therefore the approximate size of a message, attachment chunk, voice note, or MLS handshake/commit. It can also total sizes per mailbox, per connection, and per direction.
3. **Ephemeral routing mailbox IDs.** Every mailbox ID used when submitting or collecting an envelope; when a mailbox is created, polled, collected, emptied, expired, or deleted; and which connections touch which mailbox IDs for as long as the mailbox exists. Mailbox IDs are required for routing and are therefore visible by design.
4. **Arrival and pickup timing.** When each envelope arrives at the relay, when it is collected or expires, each client's polling cadence, and burst patterns. This allows inference of online/offline state and of when a conversation is active.
5. **Envelope counts and traffic volume.** How many envelopes a mailbox receives and how many times it is collected. If several devices collect from the same mailbox, the relay can count those collections and correlate them by time.
6. **Operational and abuse-control metadata.** Time-to-live values, queue depth, rate-limit counters, error responses, and connection/operational logs kept to run the service.
7. **Network-path view.** A network observer between client and relay sees the same items as the relay's connection view (IP addresses, timing, ciphertext sizes, and the relay hostname, plus the TLS SNI unless encrypted), minus the relay's server-internal operational data.

**By design the relay does none of the following:** it never inspects, parses, or indexes ciphertext or payloads; it never stores envelopes permanently; it deletes each envelope after collection or TTL expiry; it never keeps contact lists; and it generates no per-user accounts.

---

## 6. What the Relay Cannot Observe

1. **Sender identity.** Display name, avatar, cryptographic identity key, device identity, or which human or device submitted an envelope. Envelopes carry no authenticated sender field in the clear.
2. **Recipient identity.** Display name, avatar, identity key, device identity, or which human a mailbox belongs to.
3. **Group membership and roster.** Who belongs to a group, the MLS group ID, admin or membership changes, or which devices belong to the same user. All MLS group state travels inside ciphertext.
4. **Message plaintext and content.** Text, attachment and voice-note contents, attachment file names and MIME types, reactions, replies, edits, deletions, read receipts, and typing indicators. All of this is inside the MLS ciphertext.
5. **Message creation timestamps.** The time a message was created is supplied by the client and carried inside the encrypted application payload. The relay only sees the time an envelope *arrived at the relay*, which the sender can delay, batch, or randomize.
6. **Contacts and social graph.** Address book, contact list, Saved Messages contents, conversation list, and message history.
7. **Permanent message history.** There is no archive on the server to subpoena, breach, or mine. The relay holds each envelope only in an ephemeral queue until collection or expiry.
8. **Account credentials and PII.** There are no accounts, phone numbers, email addresses, usernames, or passwords. The 6-digit PIN and the 12-word recovery phrase never leave the device in plaintext.
9. **Key material.** MLS private keys, identity private keys, and plaintext key backups are never sent to the relay. An automatic key backup is encrypted on-device before it is uploaded to iCloud Drive / Google Drive; the relay is never in that path.
10. **Identity linkage across mailboxes.** The relay is never told that two mailbox IDs belong to the same client or user. Any linkage is limited to what traffic analysis can infer (Section 7).

---

## 7. Residual Metadata Leakage

Encryption protects content, not the fact that communication happened. Moka is honest about what remains:

- **Traffic correlation.** IP address plus timing can link multiple ephemeral mailbox IDs to one client or network over time. Using Tor or a VPN reduces IP-level linkage, but timing and volume correlation remain possible.
- **Size and timing leak.** Envelope size and send cadence leak information even when contents are encrypted: a very short plaintext versus an attachment, bursts during an active conversation, or MLS commit sizes that hint at roster changes. Padding and cover traffic are possible future mitigations, not claims made today.
- **Mailbox lifetime linkage.** Every envelope queued in the same mailbox is trivially linkable to every other envelope in that mailbox, both by the relay and by anyone who obtains the mailbox ID. Mailbox IDs are therefore ephemeral, short-lived routing handles. They are never durable identities, are never derived from a phone number, email address, username, or identity key, and must be rotated.
- **Multi-device collection.** If several devices collect from the same mailbox, the relay can count and correlate those collections.
- **Backup metadata.** iCloud Drive / Google Drive can see that an encrypted backup blob exists, how large it is, and when it was updated. They cannot read its plaintext or obtain the key from it.
- **Dishonest or compromised relay.** An operator can violate the no-logging policy, retain metadata, or be compelled to hand over whatever it holds. Confidentiality therefore never depends on the relay behaving honestly; relay misbehaviour can only affect availability and metadata.
- **Global observers.** An adversary who sees many connections or many relay instances can perform stronger correlation than any single relay connection shows.

---

## 8. Adversary Capabilities and Required Client Behaviour

The relay is untrusted and may:

- drop, delay, reorder, duplicate, replay, or withhold envelopes;
- inject garbage or malformed envelopes;
- selectively deny service to a mailbox, connection, or client;
- retain and analyse all metadata listed in Section 5.

The relay **cannot** forge valid MLS ciphertext or read encrypted content. To keep that guarantee meaningful, `moka-core` must:

- authenticate and decrypt every MLS message and refuse to act on anything that fails authentication;
- treat relay ordering as advisory and let MLS state and the local database decide canonical order;
- reject replays and suppress duplicates;
- retry unsent envelopes from its outbox and tolerate relay downtime without blocking the UI;
- treat every relay-visible byte except the routing wrapper as opaque;
- show the verified badge only after in-person QR verification; magic links and 3-word codes bootstrap an encrypted session but do not by themselves prove who is on the other end.

---

## 9. Out of Scope for This Threat Model

- **Compromised endpoint.** Malware, keyloggers, rooted or jailbroken operating systems, a malicious OS or cloud account, screen capture, shoulder surfing, or lock-screen notification previews.
- **Malicious or coerced participants.** Anyone you message can screenshot or forward what you send. Moka does not claim deniability against a conversation partner.
- **Coercion.** Being forced to reveal the PIN, recovery phrase, or an unlocked device.
- **Traffic-analysis resistance and anonymity.** Moka does not claim to hide that a client is connecting to Moka or that encrypted traffic is occurring. It is not a mixnet or anonymity system.
- **Supply-chain compromise.** Compromise of toolchains, dependencies, app stores, or update channels.
- **Device side channels.** Power, timing, electromagnetic, or speculative-execution attacks against the client device.
- **Post-quantum security.** Not claimed.

---

## 10. Change Control

Any new relay-visible field, endpoint, header, log entry, or metric must be added to Sections 5 and 7 of this document **before** it is merged. Changes to `moka-protocol` or `moka-server` that widen what the relay can observe require an update to this file as part of the same change. `docs/ARCHITECTURE.md` records the matching wire boundaries.
