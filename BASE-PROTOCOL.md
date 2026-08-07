# DatAfri Base Protocol

**Version:** 0.1

**Revision:** 14

**Status:** Draft, open for community review

**License:** Creative Commons Attribution 4.0

**Repository:** https://github.com/nero1/datafri

**Author:** Anthony E. Areghan

---

## 1. Purpose and scope

The DatAfri Base Protocol defines a minimal, portable record structure for data systems built for African deployment contexts. It addresses three problems that existing global standards leave unsolved for this environment: how records should behave when created offline and synchronized later; how privacy declarations should travel with data rather than sitting in a separate policy document; and how data deletion, particularly consent revocation, should be structurally irreversible rather than dependent on organisational process.

The protocol is transport-agnostic. Records may travel over HTTP, MQTT, USB, mesh radio, SMS gateway, or any other medium that can carry a byte sequence. Security is a property of the record, not of the network it traverses. The base protocol defines a JSON canonical form for cryptographic operations and a CBOR binary form for wire transmission; see Section 16 for the binary profile.

The base protocol defines only what every domain needs in common. Domain-specific record structures are defined in separate domain protocols such as DatAfri Health and DatAfri Learn, which extend this base by specifying the contents of the `payload` field.

This document is accompanied by DESIGN-NOTES.md, which explains the reasoning behind non-obvious design decisions.

---

## 2. How a DatAfri record fits together

A DatAfri record is a single JSON object with seven top-level blocks.

```
+--------------------------------------------------+
|  record_type  (unsigned, routing only)           |
|  Fast routing signal. The authoritative value    |
|  is envelope.record_type (signed).               |
+--------------------------------------------------+
|  envelope                         [SIGNED]       |
|  Identity, causal history, signed record type,   |
|  signed deletion marker, signed integrity and    |
|  anchor requirement flags, signed overflow hash  |
|  for the integrity array, signed chain head for  |
|  integrity history binding, and the minimum spec |
|  version a receiver must understand.             |
+--------------------------------------------------+
|  privacy                          [SIGNED]       |
|  Current consent state, classification,          |
|  identifiability, retention, and jurisdiction.   |
|  Audit trails (consent history, minimization)    |
|  travel as detachable bundles; only their        |
|  overflow hashes remain in the live block.       |
+--------------------------------------------------+
|  payload                          [SIGNED]       |
|  Domain-specific data. Structure defined by      |
|  the applicable domain protocol.                 |
+--------------------------------------------------+
|  integrity                        [ACTIVE ENTRY] |
|  Contains the single active signing entry. Full  |
|  signing history travels as a detachable         |
|  integrity bundle requested by peers that need   |
|  audit history. The active signature covers      |
|  integrity_chain_head in the signed envelope,    |
|  binding the entire prior chain.                 |
+--------------------------------------------------+
|  sync                             [UNSIGNED]     |
|  Mutable sync state, receiver-computed trust,    |
|  conflict timing, and attestations.              |
+--------------------------------------------------+
|  anchor                           [RESERVED]     |
|  Typed placeholder for the DatAfri Anchor        |
|  extension. All five keys present and null in    |
|  v0.1.                                           |
+--------------------------------------------------+
```

**Why three signed blocks.** The sync block holds fields that must change as the record moves through systems. Signing it would invalidate the signature on every record a receiver touched. Everything security-relevant belongs in the three signed blocks.

**Why the integrity array carries only the active entry on the wire.** Historically the full array travelled with every copy. For a medical record modified twenty times, that added 10-12 KB of signing history to every sync message, whether or not the peer needed audit history. The active entry plus the `integrity_chain_head` binding in the signed envelope is sufficient to verify current state and detect fabricated history. Full history travels on demand in an integrity bundle. See Section 12 and DESIGN-NOTES.md.

**Why audit trails are detachable.** Consent history and minimization audit entries were the second largest variable-size element after the payload. They are needed for compliance review, not for routine data operations. Removing them from the live privacy block and retaining only cryptographic commitments (the overflow hashes) cuts the live record size dramatically while keeping the audit trail verifiable. See Section 11 and DESIGN-NOTES.md.

**Why deletion certificates are standard records.** A separate certificate object with its own signature structure meant a second code path, a second schema, and a second set of validation rules in every implementation. Deletion certificates are now first-class DatAfri records with `record_type: "deletion_certificate"`. They propagate via the same sync mechanism as any other record. See Section 13.

**Why `must_understand_version` is in the signed envelope.** Stripping it from the unsigned sync block would let forward-compatibility silently downgrade security. It must be signed.

**Why `anchor_required` is in the signed envelope.** Without a signed flag, an attacker can strip anchor data from any record. Because the envelope shape locks at v1.0 for ten years, this flag is reserved now.

**Why `integrity_chain_head` is in the signed envelope.** The active signature covers the envelope, which includes this field. Because `integrity_chain_head` equals the hash of the prior last entry, the active signature transitively commits to every prior entry's exact bytes. A first-time receiver can detect fabricated signing history without needing the full bundle. See DESIGN-NOTES.md.

**The v1.0 stability commitment.** From v1.0 onward, the base protocol commits to ten years of backward compatibility within the v1.x line.

---

## 3. Security completeness of v0.1

This section is placed prominently because it matters for deployment decisions.

v0.1 provides structural privacy guarantees and tamper detection for records with `valid_trusted` signatures. Three gaps will be resolved at v1.0.

First, `valid_trusted` status depends on an out-of-band key trust registry this specification does not define. The guarantees are only as strong as the registry's own security.

Second, there is no key revocation mechanism. A compromised signing key produces valid signatures until manually removed from the registry. The `key_revocation_attestation` type in `security_attestations` provides a propagation path as an interim measure, but the attestation lives in the unsigned sync block and can be stripped by a relay.

Third, vector clock counters are not cryptographically bound to per-device signatures. A single signing device can inflate another device's counter. The trust-gate mitigation (join clock advances only after full validation, only from `valid_trusted` sources for sensitive records) substantially limits the practical attack surface, but the structural gap is not resolved until v1.0.

Deployments using v0.1 with real sensitive data must operate strong out-of-band key management. The structural privacy guarantees (consent, classification, deletion propagation) are operational in v0.1.

---

## 4. Definitions

**Record.** A JSON object conforming to this specification.

**Producer.** A system or device that creates or modifies records.

**Consumer.** A system that receives and processes records from other producers.

**Active integrity entry.** The single integrity entry carried inline in the `integrity` field of the live record. It is the last entry in the full integrity chain whose algorithm is not on the deprecation list.

**Integrity bundle.** A detachable object containing the full ordered signing history for a record. Exchanged on demand or during audit syncs. Structure defined in Section 12.5.

**Audit bundle.** A detachable object containing the `consent_history` and `minimization` arrays for a record. Exchanged on demand or during compliance review. Structure defined in Section 11.8.

**Tombstone.** A record whose `sync.sync_state` is `deleted` and whose `envelope.deletion` is populated with a signed deletion marker.

**Propagated consent-revocation husk.** A tombstone whose `payload` has been replaced with `{}` and whose `integrity` field carries an empty array, validated by receivers against its associated deletion certificate. See Section 13.1.

**Deletion certificate.** A DatAfri record with `record_type: "deletion_certificate"` that records the permanent, signed fact of a tombstone's purging. See Section 13.2.

**Revocation propagation object (RPO).** A record with `envelope.record_type: "revocation_propagation_object"` that carries a consent revocation event to peer systems.

**Deprecated device.** A device whose `clock_pruned` entry has aged out of the rolling window and whose device index is not in the active `vector_clock`.

**Join clock.** The element-wise maximum of vector clocks observed for a record ID. The anti-replay high-water mark.

**Device index table.** A deployment-local mapping between short integer indices (uint16) and full device ID strings. Exchanged at sync session start. Used in the CBOR binary profile and in the `vector_clock` and `clock_pruned` structures. See Section 9.6.

**Signing input.** The bytes over which an integrity signature is computed. Defined in Section 12.2.

**Hash value.** A value of the form `s256:<base64url>` where `s256` denotes SHA-256 and `<base64url>` is the standard base64url encoding (RFC 4648 Section 5) of the 32-byte hash output with no padding. Future algorithm prefixes: `s384` (SHA-384), `s512` (SHA-512), `pq1` (reserved for post-quantum).

**Protocol epoch.** 2024-01-01T00:00:00Z (Unix epoch seconds: 1704067200). The earliest valid `envelope.created_at` value.

**JCS.** The JSON Canonicalization Scheme defined in IETF RFC 8785. Mandatory for all signature and hash computations in this specification.

**CBOR deterministic encoding.** The deterministic encoding rules defined in IETF RFC 8949 Section 4.2. Used for the binary wire profile.

---

## 5. Design principles

**Offline-first.** Records must be creatable, modifiable, and meaningful without network connectivity.

**Integrity is a property of the cargo, not the road.** Sensitive records are signed at each modification regardless of transport.

**Integrity means tamper detection, not source authentication.** A valid signature proves a record was not altered after signing. Source authentication requires out-of-band key trust.

**Privacy travels with data.** Consent, classification, and minimization history are structural fields in every record.

**Deletion is irreversible among conforming nodes.** Consent revocations propagate structurally. A deletion overriding a signed live record must be backed by a signed deletion marker in the envelope.

**Unsigned records have no tamper protection or deletion authentication.** `public` and `internal` records carry no integrity block. Do not use these classifications for data whose integrity or deletion authenticity matters.

**Storage is bounded.** Every repeating structure has a defined maximum size.

**No silent data loss.** Records from deprecated or uncertain sources surface for human review rather than being silently discarded.

**Security-relevant fields belong in the signed envelope.** Any field whose value determines whether security checks run must be in the signed envelope.

**Validation precedes state advancement.** The join clock and other receiver-side state are advanced only after the full five-stage validation pipeline has passed.

**Separate cryptographic form from wire form.** JCS-based canonicalization governs all signing and hashing. Wire transmission uses the most efficient available encoding, currently CBOR binary per Section 16.

---

## 6. Record types

| Value | Meaning |
|---|---|
| `record` | A standard data record. |
| `revocation_propagation_object` | A consent revocation event being propagated to peers. |
| `deletion_certificate` | A permanent signed record of a tombstone's purging. Always `integrity_required: true`. |

---

## 7. Record structure

```json
{
  "record_type": "record",
  "envelope": {},
  "sync": {},
  "privacy": {},
  "integrity": [],
  "anchor": {},
  "payload": {}
}
```

**`record_type`**: top-level routing field. Unsigned. Authoritative value is `envelope.record_type`.

**`envelope`**: Required. Covered by the integrity signature.

**`sync`**: Required. Not covered by the integrity signature.

**`privacy`**: Required. Covered by the integrity signature. Contains current consent state and classification only; audit arrays are in detachable bundles.

**`integrity`**: Required to be present; must never be absent. Contains the single active integrity entry for live records, or `[]` for unsigned records and propagated husks. The full signing history is in the integrity bundle.

**`anchor`**: Required in v0.1. Five null-valued keys.

**`payload`**: Required. Covered by the integrity signature. Maximum uncompressed size: 10 MB. Reject with `ERR_PAYLOAD_SIZE_EXCEEDED` if exceeded. Domain protocols may set smaller limits.

Application extensions prefixed `x_<vendor>_` are permitted in `sync` or `payload` only.

**Total record size ceiling.** A live record must not exceed 5 MB serialized (JSON) or 3 MB (CBOR). With audit trails detached, typical live records are well under 10 KB; these ceilings guard against pathological cases. Reject with `ERR_RECORD_SIZE_EXCEEDED`. Integrity bundles and audit bundles are transmitted separately and have their own size limits defined in Sections 11.8 and 12.5.

---

## 8. Record identity (Primitive 1)

### 8.1 Format

```
datafri-<domain>-<source>-<timestamp>-<entropy>
```

**`<domain>`**: two to twelve lowercase alphabetic characters. Reserved values: `health`, `learn`, `watch`, `base`, `test`.

**`<source>`**: lowercase alphanumeric characters and hyphens, maximum 64 characters. Must not end with a segment of exactly ten decimal digits or exactly sixteen lowercase hexadecimal characters. Must not end with a (ten-digit, sixteen-hex) terminal pair.

**`<timestamp>`**: exactly ten decimal digits representing Unix epoch seconds at creation. Informational; the authoritative creation time is `envelope.created_at`.

**`<entropy>`**: exactly sixteen lowercase hexadecimal characters (64 bits) from a cryptographically secure random source.

### 8.2 Parsing

1. First segment: `datafri`.
2. Second segment: `<domain>`.
3. Last segment: `<entropy>`.
4. Second-to-last segment: `<timestamp>`.
5. Everything between `<domain>` and `<timestamp>`, joined by hyphens: `<source>`.

### 8.3 Example

```
datafri-health-asibi-kano-7f3a9b2c-1716381600-a1b2c3d4e5f6a7b8
```

---

## 9. Envelope (Primitive 2)

```json
{
  "envelope": {
    "id": "datafri-health-asibi-kano-7f3a9b2c-1716381600-a1b2c3d4e5f6a7b8",
    "record_type": "record",
    "version": 3,
    "spec_version": "0.1",
    "domain_version": "0.1",
    "created_at": 1716381600,
    "device_idx": 0,
    "integrity_required": true,
    "anchor_required": false,
    "must_understand_version": null,
    "deletion": null,
    "integrity_overflow_hash": null,
    "integrity_chain_head": null,
    "pruned_version_sum": 0,
    "vector_clock": [[0, 2, 1716385000], [1, 1, 1716390000]],
    "clock_pruned": []
  }
}
```

### 9.1 Field definitions

**`id`**: record identifier per Section 8. Set at creation; never changes.

**`record_type`**: authoritative record type. Covered by the signature. Receivers must verify this matches the top-level `record_type` after signature verification.

**`version`**: equal to `pruned_version_sum` plus the sum of all version values in `vector_clock`. Derived; must not be set independently.

**`spec_version`**: protocol version at creation. Set at creation; never changes.

**`domain_version`**: domain protocol version governing the payload. Null when no domain extension is in use. Set at creation; never changes.

**`created_at`**: Unix epoch seconds of original creation. Set at creation; never changes. Authoritative for all retention calculations. Must be within seven days of the timestamp in the record ID. Must not be before the protocol epoch (1704067200). Applies at every version.

**`device_idx`**: integer index of the device making the current modification, resolved via the device index table (Section 9.6). Updated on each modification. The source component of the resolved device ID must match the source component of the `key_id` in the active integrity entry.

**`integrity_required`**: boolean. True when classification is `sensitive_personal`, `medical`, or `minor`. Signed; stripping the integrity entry while this is true is detectable.

**`anchor_required`**: boolean. False for most records. For `medical` or `minor` records with `retention_days` exceeding 3,650, set to true when the Anchor extension is available. In v0.1, `anchor_required: true` with a null anchor block routes to the review queue with a warning; it is not a hard rejection.

**`must_understand_version`**: null for v0.1. When a future version adds security-relevant semantics, it sets this to the minimum `spec_version` a receiver must understand before processing safely. A receiver that cannot satisfy this routes to review.

**`deletion`**: null for live records. Populated with a signed deletion marker when tombstoned:

```json
{"type": "admin_correction", "at": 1716395000}
```

`type` is one of the `deletion_type` values from Section 13.2. The deletion-wins rule fires only when this field is populated.

**`integrity_overflow_hash`**: null until integrity entries are evicted. Updated as: `new = s256(JCS({"prev": current_hash, "evicted": JCS(evicted_entry)}))`.

**`integrity_chain_head`**: null for the first signing. For every subsequent signing, set to the hash of the current last integrity entry's canonical form before appending the new entry. The active entry's `prev_entry_hash` must equal this value. Because this field is in the signed envelope, the active signature transitively commits to the entire prior chain.

**`pruned_version_sum`**: integer, default 0. Accumulates version contributions of pruned vector clock entries.

**`vector_clock`**: array of three-element tuples `[device_idx, version, last_contributed_at]`. Each tuple represents one device's contribution. `device_idx` is a uint16 index into the deployment's device index table. `version` is a uint32 modification count. `last_contributed_at` is a uint32 Unix timestamp. Maximum 128 tuples. Sorted by `device_idx` for canonical form.

Example with two devices:
```json
[[0, 2, 1716385000], [1, 1, 1716390000]]
```

**`clock_pruned`**: array of objects representing pruned entries:

```json
{"idx": 7, "device_hash": "s256:base64url...", "pruned_at": 1716381600, "record_types_produced": ["health"]}
```

`idx` is the device index at the time of pruning. `device_hash` is `HMAC-SHA256(key=per_deployment_secret, data=record_id || device_id_string)` encoded as an `s256:` hash value. The per-deployment secret is a 32-byte random value generated at deployment initialisation, never transmitted with records. Deprecated-device detection (Section 9.5 and validation rule 39) must compute the same function. When a receiver encounters a `clock_pruned` entry from an unknown deployment, route to review.

`pruned_at` is when the entry was removed. `record_types_produced` is a best-effort list; empty if not tracked.

### 9.2 Modification procedure

1. Increment this device's `version` in `vector_clock`.
2. Update `last_contributed_at` to current time.
3. Recompute `envelope.version`.
4. Update `sync.modified_at`.
5. If producing a tombstone, populate `envelope.deletion`.
6. If the record requires integrity: compute the new `integrity_chain_head` (hash of the current active entry's canonical form), then produce a new signing entry per Section 12.3 and replace the `integrity` array with the single new entry.
7. Recompute `sync.record_hash`.

### 9.3 Vector clock semantics

The vector clock tracks causal history across devices. Comparing two clocks determines whether one came definitively after the other, or whether both are concurrent. Deletion always wins concurrent conflicts when `envelope.deletion` is populated. When relevant `clock_pruned` entries exist, resolution escalates to `manual_review_required`.

**Note on clock counter binding.** The `vector_clock` object is inside the signed envelope and its values can be set by whoever signs the current modification. The trust-gate on join clock advancement mitigates the practical attack surface for sensitive records. See Section 3.

### 9.4 Vector clock bounding

When `vector_clock` exceeds 128 entries, prune the oldest by `last_contributed_at`:

1. Add their `version` values to `pruned_version_sum`.
2. Add a `clock_pruned` entry with `idx`, `device_hash`, `pruned_at`, and `record_types_produced`.
3. Record a `vector_clock_pruned` transformation in the audit bundle.
4. Remove the entries.

**Rolling window.** Entries with `pruned_at` older than three years must be removed, except for `medical` or `minor` records, which retain pruned entries for ten years.

**When a pruned device reappears.** Remove its matching `clock_pruned` entry. A device index appearing in both `clock_pruned` and `vector_clock` simultaneously is invalid; reject with `ERR_PRUNED_ENTRY_AMBIGUOUS`.

### 9.5 Deprecated device handling

A device is deprecated when its `clock_pruned` entry has aged out and its index is not in the active `vector_clock`.

When a deprecated device pushes records:

1. It must set `sync.sync_uncertain: true`.
2. Receiving systems independently verify: compute `HMAC-SHA256(key=deployment_secret, data=record_id || device_id_string)` and check against `clock_pruned`. If a match is found and the device is not in the active clock, override `sync_uncertain` to `true` and record an `uncertainty_override` attestation.
3. All `sync_uncertain: true` records route to the uncertainty review queue.
4. The deprecated device performs a full state pull from peers.

### 9.6 Device index table

The device index table is a deployment-local mapping between uint16 integer indices and full device ID strings. It enables compact vector clock encoding and is the primary optimization enabling the CBOR binary profile.

**Format:**

```json
{
  "deployment_id": "facility-kano-01",
  "table_version": 1,
  "entries": [
    {"idx": 0, "device_id": "asibi-kano-7f3a9b2c"},
    {"idx": 1, "device_id": "facility-kano-01"}
  ]
}
```

**Exchange.** The table is exchanged at sync session start. The base protocol defines the table format; the handshake mechanism is left to implementations since it varies by transport. Implementations must declare their table management approach in `DATAFRI-CONFORMANCE.md`.

**Index assignment.** Indices are assigned sequentially per deployment and never reused, even when a device is retired. Maximum 65,535 devices per deployment (uint16 range). Deployments exceeding this limit must partition by organisational unit.

**Resolution.** When processing a record, resolve `device_idx` values to full device ID strings using the local table before applying any rule that references device IDs (source matching, deprecated device detection, key source verification).

**Cross-deployment records.** When a receiver encounters a record whose device indices do not resolve against its own table, it must treat the vector clock as unresolvable and route to review rather than applying clock-based rules. The full device ID strings are recoverable from the originating deployment's table.

---

## 10. Sync block (Primitive 3)

```json
{
  "sync": {
    "sync_state": "pending",
    "sync_uncertain": false,
    "modified_at": 1716381600,
    "conflict_detected_at": null,
    "record_hash": "s256:a3f1...",
    "trust_status": "unsigned",
    "partial_compatibility": null,
    "attestations": [],
    "attestations_overflow_hash": null,
    "security_attestations": [],
    "security_attestations_overflow_hash": null
  }
}
```

### 10.1 record_hash

`record_hash` is the hash of the JCS canonicalization of:

```json
{
  "envelope_hash": "s256:<hash of JCS(envelope)>",
  "privacy_hash":  "s256:<hash of JCS(privacy)>",
  "payload_hash":  "s256:<hash of JCS(payload)>",
  "active_entry_hash": "s256:<hash of JCS(active integrity entry)>"
}
```

Each component hash is computed independently before assembling this object. `active_entry_hash` is `s256:` null-valued for unsigned records (`integrity: []`). The hash of this assembled object is the `record_hash`.

Including `active_entry_hash` means two records with identical content but different active signing entries produce different `record_hash` values, making signing-history manipulation visible in the anti-replay cache. The full integrity history is not included because it is no longer inline.

### 10.2 Field definitions

**`sync_state`**: one of `pending`, `synced`, `conflict`, `deleted`. `deleted` valid only when `envelope.deletion` is populated.

Tombstones propagate to all peers regardless of `consent.granted`. Consent-revocation tombstones propagate as husks with `identifiability: pseudonymized`.

**`sync_uncertain`**: boolean, default `false`. Receiver-computed; sender's value is advisory only.

**`modified_at`**: Unix epoch seconds of the most recent modification. The `latest_modified_at` conflict rule is unsafe in adversarial contexts; prohibited for `sensitive_personal`, `medical`, and `minor` records.

**`conflict_detected_at`**: Unix epoch seconds when the conflict was first observed.

**`trust_status`**: receiver-computed. One of `unsigned`, `invalid`, `valid_untrusted`, `valid_trusted`. Always recomputed from scratch. Receivers must not forward the incoming value; strip or recompute before forwarding.

**`sync_uncertain` forwarding rule.** Strip or recompute before forwarding; never pass through the sender's value.

**`partial_compatibility`**: null normally. Set to the incoming `spec_version` string when processing under forward-compatibility rules.

**`attestations`**: ordered array of receiver-added signed statements. Cap: 100 entries. Overflow chained into `attestations_overflow_hash`. Standard types: `review_accepted`, `review_rejected`, `merge_decision`.

**`attestations_overflow_hash`**: chained hash of evicted attestation entries.

**`security_attestations`**: cap 500 entries. Preferential eviction: invalid and unverifiable entries removed first; verified security-relevant entries retained. Overflow chained into `security_attestations_overflow_hash`. Types: `uncertainty_override`, `trust_downgrade`, `permanently_unresignable`, `key_revocation_attestation`, `join_clock_reset`.

A `key_revocation_attestation` entry:

```json
{
  "type": "key_revocation_attestation",
  "revoked_key_id": "datafri-key-health-asibi-kano-7f3a9b2c",
  "reason": "device_compromised",
  "by": "facility-kano-01",
  "at": 1716401000,
  "algorithm": "ed25519",
  "key_id": "datafri-key-base-facility-kano-01",
  "public_key": "ed25519:<base64url-32-bytes>",
  "signature": "<base64url-signature>"
}
```

Receivers encountering this from a `valid_trusted` source must downgrade `trust_status` for any record whose active entry uses `revoked_key_id`, regardless of `signed_at`. The attestation is an interim mechanism; it lives in the unsigned sync block and can be stripped. See Section 3.

Other attestation entries follow the same structure with `type`, `by`, `at`, `reason`, `algorithm`, `key_id`, `public_key`, `signature`.

**Review queue protection.** The uncertainty review queue and conflict review queue must apply the same lane-segregation model as the RPO queue (Section 13.5): a trusted lane for records with `trust_status: valid_trusted` from non-misbehaving peers, an untrusted lane for all others, both with per-peer rate limits. The per-peer misbehavior counter must trigger throttling once it crosses a declared threshold.

### 10.3 Anti-replay

**Pipeline ordering.** The five-stage validation pipeline (Section 17) runs before any receiver-side state is advanced. The join clock updates only after all five stages pass.

Receiving systems maintain a per-record join clock: element-wise maximum of all vector clocks observed for that record ID across fully-validated records. Maximum 256 device indices per record join clock; overflow routes to review.

**Join clock advancement.** Advanced only by records passing all five stages. For `sensitive_personal`, `medical`, and `minor` records, only from `valid_trusted` records. For `public` and `internal`, any fully-validated record advances the clock.

When a record arrives:

| Condition | Action |
|---|---|
| Same ID, incoming clock dominated by join clock | Stale; discard |
| Same ID, same clock hash, same record_hash | Duplicate; discard |
| Same ID, same clock hash, different record_hash | Conflict; route to appropriate review lane |
| Same ID, incoming clock dominates or concurrent | Candidate update; run full validation pipeline |
| Deletion certificate exists (trusted, authority met) | Reject |

**Chain-extension adoption.** When an incoming record has the same vector clock as a held version but a longer integrity bundle (more historical entries), and the three signed blocks are byte-identical, adopt without flagging a conflict.

**Pruning adoption.** When an incoming record has the same vector clock and the integrity arrays differ only because the held version's oldest entries were evicted to `integrity_overflow_hash`, and content is byte-identical, adopt as canonical.

**Join clock persistence.** For `sensitive_personal`, `medical`, and `minor` records: persist to durable storage (fsync) before acknowledging receipt. On restart load the persisted cache; if unavailable enter safe mode (all sensitive records to review) until a trusted peer restores state. Append a `join_clock_reset` attestation to any sensitive record processed after a cache reset. For `public` and `internal`: in-memory state is sufficient.

Join clocks for `sensitive_personal`, `medical`, and `minor` records are retained for the full `retention_days`. Others: ninety-day rolling window.

Reject records with `created_at` more than twenty-four hours in the future. Records with `signed_at` older than ninety days route to the uncertainty queue.

**Cache capacity.** When the join clock cache is full, reject new record IDs with `ERR_ANTI_REPLAY_CACHE_FULL`. Level 2 conformance requires minimum 100,000 record IDs for the sensitive record join clock cache.

### 10.4 Conflict autoresolution

After ninety days from `conflict_detected_at`, apply a documented deterministic policy. Requirements: deterministic, documented in `DATAFRI-CONFORMANCE.md`, non-destructive (losing payload preserved as RFC 6902 JSON Patch, gzip level 6, base64url-encoded, max 64 KB per entry). Conflict diffs inherit source classification and must be deleted on consent-revocation tombstone.

| Classification | Default after ninety days |
|---|---|
| `public`, `internal` | `highest_version` |
| `sensitive_personal`, `medical`, `minor` | `manual_review_required` unless domain protocol defines explicit non-destructive merge |

When relevant `clock_pruned` entries exist, `manual_review_required` applies regardless.

| Rule | Behaviour |
|---|---|
| `highest_version` | Higher `envelope.version` wins. |
| `latest_modified_at` | Higher `sync.modified_at` wins. Prohibited for sensitive records. |
| `manual_review_required` | Human decision required. |
| `domain_defined` | Defined by domain protocol; cite name and version. |

---

## 11. Privacy declaration (Primitive 4)

The privacy block travels with every record and is covered by the integrity signature. It carries the current consent state and classification only. The audit trails (`consent_history` and `minimization`) are detached into audit bundles (Section 11.8); only their overflow hashes remain in the live block as cryptographic commitments.

```json
{
  "privacy": {
    "consent": {
      "granted": true,
      "granted_at": 1716381600,
      "revoked_at": null,
      "granted_by": "subject",
      "legal_basis_reference": null,
      "scope": ["direct_care"],
      "expires_at": null,
      "revocable": true
    },
    "consent_history_overflow_hash": null,
    "classification": "sensitive_personal",
    "identifiability": "direct",
    "subject_present": true,
    "minimization_overflow_hash": null,
    "retention_days": 365,
    "jurisdiction": ["NG"],
    "applicable_laws": ["ng_ndpa_2023", "malabo"]
  }
}
```

### 11.1 Consent

**`granted`**: boolean. If `false` and this record is not an RPO, tombstone, or husk, must not be transmitted outside the originating device.

**`granted_at`**: required when `granted` is `true`.

**`revoked_at`**: required when `granted` is `false`. Use `revoked_at` as the reference timestamp for the data-use prohibition.

**`granted_by`**: one of `subject`, `guardian`, `legal_basis`, `implied`. `implied` requires `subject_present: false` and must not carry any of the five affirmative-only scope values.

**`legal_basis_reference`**: required when `granted_by` is `legal_basis`. Values: `public_health_emergency`, `court_order`, `vital_interests`, `legal_obligation`, `official_authority`.

**`scope`**: array of permitted uses. Must always be present.

| Value | Permitted use |
|---|---|
| `direct_care` | Providing the service the subject sought |
| `aggregation` | Anonymised aggregate statistics |
| `research` | Formal research under ethical review |
| `public_health_reporting` | Reporting to government health authorities |
| `alerts` | Automated alerts to relevant systems |
| `cross_border_transfer` | Transmission outside the collection jurisdiction |
| `commercial_use` | Use by commercial third parties |
| `ai_inference` | Inference by an AI or ML model |
| `ai_training` | Training an AI or ML model |
| `automated_decision_support` | Automated decision-making affecting the subject |

The last five require explicit subject or guardian grant. Incompatible with `granted_by: implied`. Record their use in the audit bundle's minimization entries.

**`expires_at`**: optional. When passed, `consent.granted` is treated as `false`. Issue an RPO with `revocation_type: "consent_expired"` within seven days.

**`revocable`**: advisory only. RPOs are processed unconditionally.

### 11.2 Classification

| Value | Sensitivity |
|---|---|
| `public` | No privacy concerns; freely shareable |
| `internal` | Operational data with no personal information |
| `sensitive_personal` | Personal information requiring Malabo Convention protection |
| `medical` | Health information requiring additional safeguards |
| `minor` | Concerns a person under eighteen; overrides all others |

Most restrictive wins. Custom values must include `classification_base` mapping to one of the five.

**Upgrades** require immediate re-signing with new integrity entry; audit bundle records `classification_changed` and `resigned`.

**Downgrades** route to review and require a signed justification attestation. Downgrades to `internal` or `public` additionally require `identifiability: anonymous`.

### 11.3 Identifiability

Optional. When absent, treat as `direct`.

| Value | Meaning |
|---|---|
| `direct` | Direct identifiers present |
| `indirect` | Indirect identifiers that may re-identify in context |
| `pseudonymized` | Identifiers replaced with reversible pseudonyms |
| `aggregate` | Pre-aggregated counts; no individual-level data |
| `anonymous` | No known re-identification path through any field including envelope metadata, vector clock indices, `clock_pruned` hashes, and integrity key IDs |

Consent-revocation husks use `pseudonymized`, not `anonymous`, because the surviving metadata graph may re-identify rare-condition subjects.

### 11.4 Retention, jurisdiction, and applicable laws

**`retention_days`**: days from `envelope.created_at`. Most restrictive (shortest) applies when jurisdictions conflict.

**`jurisdiction`**: array of ISO 3166-1 alpha-2 codes. Required, non-empty.

**`applicable_laws`**:

| Identifier | Instrument |
|---|---|
| `malabo` | AU Convention on Cyber Security and Personal Data Protection (in force June 2023) |
| `ng_ndpa_2023` | Nigeria Data Protection Act 2023 |
| `ke_dpa_2019` | Kenya Data Protection Act 2019 |
| `za_popia` | South Africa Protection of Personal Information Act |
| `gh_dpa_2012` | Ghana Data Protection Act 2012 |
| `rw_law_058_2021` | Rwanda Law on Personal Data Protection and Privacy |

### 11.5 consent_history_overflow_hash and minimization_overflow_hash

These fields hold the chained cryptographic commitment to the full audit trail, updated as entries are added to the audit bundle: `new = s256(JCS({"prev": current_hash, "evicted": JCS(evicted_entry)}))`.

They are the link between the signed privacy block and the detachable audit bundle. A receiver with the audit bundle can verify that every entry in it is committed to by the live record's overflow hash. A receiver without the bundle still has a cryptographic proof of the audit trail's existence and integrity.

### 11.6 Demographic ID security

Demographic IDs in payloads must not be direct hashes of real identifiers. Use a random UUID with a separate internal mapping table, or an HMAC of the real identifier keyed on a per-source secret never stored in or transmitted with the record.

### 11.7 Subject presence

**`subject_present`**: boolean. When `false` and `granted_by` is `implied`, all five affirmative-only scope values are prohibited.

When minimization sets `subject_present` to `false`, the record must be re-signed and the audit bundle updated with `minimized_and_resigned`.

### 11.8 Audit bundle

The audit bundle is a detachable companion object containing the full consent history and minimization audit trail for a record. It is stored locally at both producer and receiver but is not transmitted with routine sync messages. It is requested explicitly for compliance review or audit purposes.

**Format:**

```json
{
  "record_id": "datafri-health-...",
  "bundle_version": 1,
  "consent_history": [
    {
      "granted": true,
      "granted_at": 1716300000,
      "revoked_at": null,
      "granted_by": "subject",
      "scope": ["direct_care"],
      "expires_at": null,
      "recorded_at": 1716381600,
      "changed_by_idx": 0
    }
  ],
  "consent_history_overflow_hash": null,
  "minimization": [
    {
      "transformation": "name_removed",
      "applied_at": 1716381600,
      "applied_by_idx": 0
    }
  ],
  "minimization_overflow_hash": null
}
```

`consent_history`: ordered array of past consent states. Cap: 200 entries per bundle. When exceeded, oldest entries are evicted and their chained hash stored in `consent_history_overflow_hash`.

`minimization`: ordered array of privacy transformations. Cap: 200 entries. Overflow chained into `minimization_overflow_hash`.

`changed_by_idx` and `applied_by_idx` are device index values resolved via the device index table.

**Verification.** The overflow hashes in the audit bundle must match the overflow hashes in the live privacy block. A mismatch indicates the bundle has been tampered with independently of the signed record.

**Audit bundle size limit.** Maximum 2 MB per bundle. Reject with `ERR_AUDIT_BUNDLE_SIZE_EXCEEDED`.

**Standard minimization transformation values:**

| Value | Meaning |
|---|---|
| `name_removed` | Name fields stripped or pseudonymised |
| `location_generalized` | Coordinates replaced with administrative units |
| `dates_shifted` | Dates shifted by a consistent random offset |
| `aggregation_only` | Record contains pre-aggregated counts only |
| `pseudonymized` | Identifiers replaced with reversible pseudonyms |
| `cross_source_pseudonym_replaced` | Demographic IDs replaced with aggregation-scoped pseudonyms |
| `minimized_and_resigned` | Privacy block modified and record re-signed |
| `vector_clock_pruned` | Vector clock entries pruned |
| `conflict_auto_resolved` | Conflict automatically resolved; includes rule name and diff |
| `conflict_resolved` | Conflict resolved by human; includes diff |
| `classification_changed` | Classification updated; note old and new values |
| `resigned` | Re-signed under newer algorithm or after classification change |
| `cross_border_transfer_executed` | Transmitted outside collection jurisdiction |
| `commercial_disclosure_executed` | Disclosed to a commercial third party |
| `ai_use_executed` | Used for AI inference, training, or automated decision support |

---

## 12. Integrity (Primitive 5)

The live record's `integrity` field contains the single active signing entry. The full ordered signing history is stored in an integrity bundle (Section 12.5), which travels on demand. The active signature covers `envelope.integrity_chain_head`, which is the hash of the prior last entry; this transitively commits to the entire prior chain. A first-time receiver can detect fabricated signing history without needing the full bundle.

The active integrity entry is the last entry in the full chain whose algorithm is not on the deprecation list.

### 12.1 When integrity is required

`envelope.integrity_required` declares the requirement. Required for `sensitive_personal`, `medical`, and `minor` classification. Must be consistent with classification (see validation rule 35a).

Domain protocols may require integrity for additional record types; they may not relax the base requirement.

### 12.2 Signing input and entry structure

The signing input is the JCS canonicalization of:

```json
{
  "envelope_hash": "s256:<hash of JCS(envelope)>",
  "privacy_hash":  "s256:<hash of JCS(privacy)>",
  "payload_hash":  "s256:<hash of JCS(payload)>"
}
```

Each component hash is computed independently. The `envelope` block hashed includes `integrity_chain_head` already set to the new value before hashing. The signing input is a small fixed-size object (three hash values) regardless of record content size. This is 5 to 10 times faster to sign and verify than canonicalizing the full blocks, and eliminates the cost of re-canonicalizing large payloads on every verification.

Each integrity entry:

```json
{
  "algorithm": "ed25519",
  "key_id": "datafri-key-health-asibi-kano-7f3a9b2c",
  "public_key": "ed25519:<base64url-32-bytes>",
  "content_hash": "s256:<base64url>",
  "signature": "<base64url-signature>",
  "signed_fields": ["envelope_hash", "privacy_hash", "payload_hash"],
  "signed_at": 1716381600,
  "prev_entry_hash": null
}
```

**`algorithm`**: supported in v0.1: `ed25519`, `rsa_pss_sha256` (minimum 3072-bit modulus), `ecdsa_p256_sha256`. Prefix `pq_` reserved for post-quantum algorithms.

All signatures must use canonical encodings. For `ecdsa_p256_sha256`: low-S form required. For `ed25519`: strict canonical form per RFC 8032. For `rsa_pss_sha256`: PKCS#1 v2.2 PSS canonical form. Non-canonical signatures rejected with `ERR_SIGNATURE_NONCANONICAL`.

**`key_id`**: format `datafri-key-<domain>-<source>`. The `<source>` component must match the source component of the resolved `device_id` for `envelope.device_idx`.

**`public_key`**: compact public key encoding. For `ed25519`: `"ed25519:<base64url-32-bytes>"` (44 characters plus prefix). For `ecdsa_p256_sha256`: `"p256:<base64url-33-bytes>"` (compressed point, 48 characters plus prefix). For `rsa_pss_sha256`: `"rsa:<base64url-DER>"`. This replaces SPKI-wrapped base64; the algorithm is already identified by the `algorithm` field so SPKI wrapping is pure overhead.

**`content_hash`**: `s256:` hash of the signing input at the moment of signing. For the active entry, verified against the current signing input. For historical entries in the bundle, a durable commitment verifiable against archived content.

**`signature`**: base64url-encoded signature over the signing input in canonical form for the algorithm.

**`signed_fields`**: must be exactly `["envelope_hash", "privacy_hash", "payload_hash"]`.

**`signed_at`**: Unix epoch seconds when the signature was produced. First entry: within seven days of `envelope.created_at`. Subsequent entries: after previous `signed_at`, not more than twenty-four hours in the future. In the integrity bundle, subsequent entries carry `signed_at_delta` (uint32 seconds since previous entry's `signed_at`) instead of an absolute timestamp, reducing serialization cost for records with many entries.

**`prev_entry_hash`**: null for the first entry. For each subsequent entry: `s256:` hash of the JCS canonicalization of the previous entry (including its `signature`). Must equal `envelope.integrity_chain_head` for the active entry.

### 12.3 Re-signing procedure

1. Compute `s256(JCS(current_active_entry))`. Set `envelope.integrity_chain_head` to this value.
2. Compute `envelope_hash`, `privacy_hash`, `payload_hash` from the current blocks. The envelope block being hashed already contains the updated `integrity_chain_head`.
3. Assemble the signing input object and compute `content_hash = s256(JCS(signing_input))`.
4. Produce the signature over the signing input.
5. Construct the new integrity entry. Set `prev_entry_hash` to `envelope.integrity_chain_head`.
6. Replace `integrity` with the single new entry.
7. Add the new entry to the local integrity bundle.
8. Update `sync.modified_at` and recompute `sync.record_hash`.
9. Record the appropriate transformation in the local audit bundle.

`envelope.version` is not incremented for a re-signing that makes no changes to payload or privacy content.

### 12.4 Verification

**Stage 1: Structural**
- `integrity` is present (as `[]` or a single-entry array).
- When non-empty: `signed_fields` must be exactly `["envelope_hash", "privacy_hash", "payload_hash"]`.

**Stage 2: Chain head, content hash, and signature**
- When non-empty: verify `active_entry.prev_entry_hash` equals `envelope.integrity_chain_head`. Reject with `ERR_CHAIN_HEAD_MISMATCH` if not.
- When `envelope.integrity_overflow_hash` is non-null: this is verified against the full bundle during bundle validation, not during live record validation.
- Compute component hashes from current blocks. Assemble signing input.
- Verify `content_hash` matches `s256(JCS(signing_input))`. Reject with `ERR_CONTENT_HASH_MISMATCH` if not.
- Verify signature over the signing input using canonical encoding rules. Reject with `ERR_SIGNATURE_INVALID` or `ERR_SIGNATURE_NONCANONICAL` as appropriate.
- If `integrity_required` is `true` and `integrity` is `[]`: reject with `ERR_SIGNATURE_MISSING`.

**Stage 3: Trust and key checks**
- Resolve `device_idx` via device index table. Verify source component of resolved device ID matches source component of `key_id`. Reject with `ERR_KEY_SOURCE_MISMATCH` if not.
- Compute `trust_status`. Check `security_attestations` for `key_revocation_attestation` entries affecting the active key.
- Verify `envelope.record_type` matches top-level `record_type`. On mismatch: treat as RPO, reject with `ERR_RECORD_TYPE_MISMATCH`, increment misbehavior counter.
- Check `must_understand_version`; route to review if unmet.

**Stage 4: Consent, deletion, and scope**
- Check deletion certificate store.
- Check consent state and scope.
- Validate deletion marker when `sync_state` is `deleted`.

**Stage 5: Processing constraints**
- All prior stages passed. Update receiver-side state including join clock.

### 12.5 Integrity bundle

The integrity bundle contains the full ordered signing history.

```json
{
  "record_id": "datafri-health-...",
  "bundle_version": 1,
  "entries": [
    {
      "algorithm": "ed25519",
      "key_id": "datafri-key-health-asibi-kano-7f3a9b2c",
      "public_key": "ed25519:<base64url>",
      "content_hash": "s256:<base64url>",
      "signature": "<base64url>",
      "signed_fields": ["envelope_hash", "privacy_hash", "payload_hash"],
      "signed_at": 1716381600,
      "signed_at_delta": null,
      "prev_entry_hash": null
    }
  ],
  "overflow_hash": null
}
```

`entries` is the full ordered array of all signing entries for this record, oldest first. The last entry is the active entry; it must match the inline `integrity` entry in the live record exactly. `signed_at_delta` is null for the first entry and a uint32 delta in seconds from the previous entry's `signed_at` for subsequent entries. `overflow_hash` is the current `envelope.integrity_overflow_hash` value, present for verification.

**Bundle verification.** Walk the chain from first entry to last, verifying each `prev_entry_hash`. Verify `overflow_hash` matches `envelope.integrity_overflow_hash`. Verify the last entry matches the live record's active entry exactly. Verify that `s256(JCS(entries[last]))` equals the live record's `envelope.integrity_chain_head` or (if there is only one entry) that `integrity_chain_head` is null.

**Bundle size limit.** Maximum 2 MB per bundle. Reject with `ERR_INTEGRITY_BUNDLE_SIZE_EXCEEDED`.

**Exchange.** Bundles are requested explicitly by a peer that needs audit history. They are not transmitted in routine sync. Producers must store bundles locally and serve them on request. Bundles for deleted records are retained for the tombstone retention period.

### 12.6 Algorithm deprecation

When an algorithm is deprecated, a twenty-four-month migration window opens. Records using it are accepted but receive `trust_status: "valid_untrusted"`. After the window, rejected.

For records whose signing key is lost: add a `permanently_unresignable` attestation. Such records receive permanent `valid_untrusted` and must be noted in the risk register.

### 12.7 Integer safety

No realistic record will accumulate enough modifications to approach ECMAScript 2^53. The practical safeguard is the operational bound on clock growth (128-entry cap, real modification pace). Implementations should use data types with sufficient range, but the JCS serialization layer is where precision would be lost for degenerate values, not the storage type.

---

## 13. Deletion (Primitive 6)

### 13.1 Tombstones

Deletion begins when a device makes a signed modification populating `envelope.deletion` and setting `sync.sync_state` to `deleted`. An unsigned flip of `sync_state` without the signed marker routes to review.

**Unsigned records.** `public` and `internal` records cannot carry a signed deletion marker; their deletion is unauthenticated. Do not use these classifications for records where deletion authenticity matters.

**Consent-revocation tombstone construction:**

1. Apply the revocation as a signed modification: populate `envelope.deletion`, downgrade classification to `internal` with `integrity_required: false`, set `identifiability: pseudonymized` and `subject_present: false`, add the required `trust_downgrade` attestation, and re-sign. The integrity entry is non-empty and the record validates normally.
2. Create the deletion certificate from this fully-signed tombstone.
3. For propagation: replace `payload` with `{}` and replace `integrity` with `[]`. Receivers validate the resulting husk against the deletion certificate, not against the husk's own signature. Rules 27 and 35a are explicitly carved out for husks with verified certificates.

Tombstone retention: the longer of `retention_days` or 3,650 days. Consent-revocation tombstones are permanent.

### 13.2 Deletion certificates

Deletion certificates are DatAfri records with `record_type: "deletion_certificate"`. They use standard record IDs and always have `integrity_required: true`. Using the standard record format means deletion certificates propagate via the same sync mechanism as all other records, benefit from the same integrity chain, join clock anti-replay, and validation pipeline, and require no separate code path in implementations.

```json
{
  "record_type": "deletion_certificate",
  "envelope": {
    "id": "datafri-base-<source>-<timestamp>-<entropy>",
    "record_type": "deletion_certificate",
    "integrity_required": true,
    ...
  },
  "payload": {
    "target_record_id": "datafri-health-...",
    "deleted_at": 1716381600,
    "deletion_type": "consent_revoked",
    "tombstone_hash": "s256:<base64url>",
    "last_known_record_hash": "s256:<base64url>",
    "last_known_envelope_version": 3,
    "revocation_record_id": "datafri-health-...",
    "issuer_system_id": "facility-kano-01"
  },
  "integrity": [<active signing entry>],
  ...
}
```

`tombstone_hash`: `s256:` hash of the JCS canonicalization of all seven top-level fields of the complete tombstone at the time of purging.

**Deletion authority.** Valid when the issuer satisfies at least one provable condition:

1. The issuer's source matches the target record's source component.
2. `last_known_record_hash` matches a locally held copy. Note that `record_hash` travels in the unsigned sync block and proves observation, not stored authority. Condition 2 alone is sufficient only for `consent_expired` and `guardian_withdrawal`. For `consent_revoked` and `subject_request`, condition 2 must be combined with condition 4. For all other deletion types, condition 2 must be combined with condition 3.
3. The issuer is a declared authorised processor under `applicable_laws`, documented in `DATAFRI-CONFORMANCE.md`.
4. For consent deletions: a valid RPO is traceable via `revocation_record_id` pointing to an RPO whose `revocation.target_record_id` matches this record and whose issuer satisfies condition 1 or 2.

Certificates satisfying none of the verifiable conditions route to review without triggering rejection.

**Documented blast radius.** A trusted key that has observed a record can issue condition-2-based certificates for `consent_expired` and `guardian_withdrawal`. For `consent_revoked` and `subject_request`, a traceable RPO is also required. For admin types, condition 3 is also required.

**`deletion_type`** values:

| Value | Meaning |
|---|---|
| `consent_revoked` | Subject withdrew consent |
| `consent_expired` | `consent.expires_at` was reached |
| `guardian_withdrawal` | Guardian withdrew consent for a minor |
| `legal_order` | Court or regulatory deletion requirement |
| `data_breach_response` | Deletion as part of a breach response |
| `admin_correction` | Administrative error correction |
| `deceased_subject` | Following subject death |
| `retention_expired` | Normal retention period elapsed |
| `subject_request` | Subject requested deletion outside a formal revocation |

Domain protocols may define additional values with a `domain:` prefix.

**Certificate retention:** consent-revocation and consent-expired certificates are permanent. All others: minimum ten years.

### 13.3 Zombie prevention

Before accepting any incoming record, check the deletion certificate store for matching `deletion_certificate` records. If a verified certificate from a trusted issuer satisfying at least one provable authority condition exists:

- `consent_revoked`, `consent_expired`, `guardian_withdrawal`, or `legal_order`: reject unconditionally.
- All other types: reject and log for human review.

Certificates satisfying no verifiable authority condition route to review without triggering rejection.

**Husk validation.** A propagated consent-revocation husk (empty `integrity`, `payload: {}`) is validated against its associated deletion certificate. Rules 27, 35a, and 35 do not apply to verified husks. A husk without a matching certificate routes to review.

### 13.4 Certificate exchange during sync

Before accepting any non-deletion record from a peer, exchange deletion certificate summaries:

```json
[{"target_record_id": "datafri-health-...", "deletion_type": "consent_revoked", "cert_created_at": 1747917600}]
```

**Store-and-forward transports.** Include a signed bundle of full deletion certificate records alongside the record batch. Receivers process the bundle before the records. Without a bundle, fall back to local certificate store only.

**Backpressure.** When the certificate store is full, reject with `ERR_CERT_STORE_FULL`.

### 13.5 Revocation propagation objects

An RPO carries a consent revocation event with `envelope.record_type: "revocation_propagation_object"`.

```json
{
  "record_type": "revocation_propagation_object",
  "envelope": {"record_type": "revocation_propagation_object", ...},
  "payload": {
    "revocation": {
      "target_record_id": "datafri-health-...",
      "target_record_hash": "s256:<base64url>",
      "revoked_at": 1716385000,
      "revocation_type": "consent_withdrawn_by_subject"
    }
  }
}
```

`target_record_hash` is evidentiary. Revocation matching is by `target_record_id` alone.

**RPO authority.** Same provable-authority conditions as deletion certificates (Section 13.2).

**Subject-initiated revocations from third-party facilities.** When a facility does not hold a copy of the target record, it cannot satisfy conditions 1 or 2. Such RPOs route to review. The thirty-day deletion deadline runs from review acceptance. The v1.0 subject key registry will provide an additional authority path.

**`revocation_type`** values: `consent_withdrawn_by_subject`, `consent_expired`, `guardian_withdrawal`, `legal_order`, `data_breach_response`, `admin_correction`, `deceased_subject`.

RPOs targeting `sensitive_personal`, `medical`, or `minor` records must have `integrity_required: true`. `valid_untrusted` RPOs targeting these classifications route to review.

RPOs are permanent records.

**RPO permanence and privacy.** `target_record_id` may be re-identifiable in small-population contexts. Legal review required before claiming full Malabo compliance. v1.0 resolution requirement.

**Pending revocation queue.**

- **Trusted lane**: `valid_trusted`, authority satisfied. Cap: 10,000 entries. Per-issuer limit: 200.
- **Untrusted lane**: `valid_untrusted` or authority unsatisfied. Cap: 1,000 entries. Per-issuer limit: 100.

RPOs must be signature-valid before queuing. When either lane is full: `ERR_REVOCATION_QUEUE_FULL`.

**On receiving an RPO:**

1. Validate `record_type` match.
2. Validate required `revocation` fields.
3. Evaluate authority per Section 13.2 conditions 1 to 4.
4. Apply trust gate: `valid_trusted` with authority applies immediately. Others route to review for `sensitive_personal`, `medical`, `minor`.
5. If target exists locally and trust gate passes: follow Section 13.1 tombstone construction, create deletion certificate record, stop using the data.
6. If target absent and trust gate passes: add to trusted queue lane.
7. Physically delete within thirty days. Minimization satisfies deletion obligation only if it achieves `identifiability: anonymous`.

---

## 14. Anchor (Primitive 7)

```json
{
  "anchor": {
    "proof_type": null,
    "root_hash": null,
    "anchored_at": null,
    "chain": null,
    "extension_version": null
  }
}
```

All five keys are present and null in v0.1. The planned DatAfri Anchor extension will use these fields for proof anchoring, source registration, and Merkle accumulation for deletion certificates. Post-quantum timestamping for long-retention records will use `pq_`-prefixed algorithm identifiers in `proof_type`. The `anchor` field cannot be added to `signed_fields` within the v1.x line; all Anchor content must be self-verifying against external sources. The signed `envelope.anchor_required` flag enables detection of anchor stripping.

Permanent boundary: the anchor field will never contain PII, domain payload data, or data requiring privacy classification.

---

## 15. Version compatibility

**Forward compatibility.** When a v1.0 system receives a v2.0 record: validate v1.0 structural requirements, accept if met, set `sync.partial_compatibility` to the incoming `spec_version`, do not modify unrecognised fields. If `must_understand_version` exceeds the receiver's version, route to review. Receiver-computed fields (`trust_status`, `sync_uncertain`) are always recomputed.

**Backward compatibility.** A v1.1 system must fully process v1.0 records.

**`spec_version` migration.** Re-wrapping: the original signed record is embedded as a nested payload in a new record under the new spec version. Formal format specified at v1.0.

---

## 16. Binary wire profile (CBOR)

This section defines the normative CBOR binary encoding for wire transmission. All cryptographic operations (signing, hashing, hash verification) use the JSON canonical form defined in the rest of this specification. CBOR is the wire encoding only; receivers decode CBOR to the canonical JSON structure before any JCS-based operation.

The separation is explicit: **canonical form for crypto, CBOR for the wire.** This pattern is used by TLS, QUIC, and the Signal protocol for the same reason: cryptographic operations need a stable, deterministic byte representation; wire transmission needs compact, fast-to-parse bytes.

### 16.1 CBOR encoding rules

1. Use RFC 8949 deterministic encoding (Section 4.2) throughout.
2. All map keys are integers as defined in Section 16.2. No string keys in CBOR maps.
3. Hash values in `s256:<base64url>` format are encoded as CBOR byte strings (major type 2), 32 bytes raw (not the string prefix and base64url encoding).
4. Timestamps are encoded as CBOR unsigned integers.
5. Device indices are encoded as CBOR unsigned integers (uint16 range).
6. Public keys are encoded as CBOR byte strings: 32 bytes raw for Ed25519, 33 bytes compressed point for P-256, DER bytes for RSA.
7. Signatures are encoded as CBOR byte strings.
8. String fields (record IDs, key IDs, algorithm names, scope values, etc.) are encoded as CBOR text strings.
9. Boolean fields use CBOR true/false.
10. Null fields use CBOR null.
11. Arrays use CBOR arrays.

### 16.2 Integer field keys

The CBOR representation uses integer keys for all map fields to eliminate string key overhead. The canonical JSON form uses string keys throughout. The mapping is normative:

**Envelope keys:**

| Integer | JSON key |
|---|---|
| 1 | `id` |
| 2 | `record_type` |
| 3 | `version` |
| 4 | `spec_version` |
| 5 | `domain_version` |
| 6 | `created_at` |
| 7 | `device_idx` |
| 8 | `integrity_required` |
| 9 | `anchor_required` |
| 10 | `must_understand_version` |
| 11 | `deletion` |
| 12 | `integrity_overflow_hash` |
| 13 | `integrity_chain_head` |
| 14 | `pruned_version_sum` |
| 15 | `vector_clock` |
| 16 | `clock_pruned` |

**Privacy keys:**

| Integer | JSON key |
|---|---|
| 20 | `consent` |
| 21 | `consent_history_overflow_hash` |
| 22 | `classification` |
| 23 | `identifiability` |
| 24 | `subject_present` |
| 25 | `minimization_overflow_hash` |
| 26 | `retention_days` |
| 27 | `jurisdiction` |
| 28 | `applicable_laws` |

**Consent sub-object keys:**

| Integer | JSON key |
|---|---|
| 30 | `granted` |
| 31 | `granted_at` |
| 32 | `revoked_at` |
| 33 | `granted_by` |
| 34 | `legal_basis_reference` |
| 35 | `scope` |
| 36 | `expires_at` |
| 37 | `revocable` |

**Sync keys:**

| Integer | JSON key |
|---|---|
| 40 | `sync_state` |
| 41 | `sync_uncertain` |
| 42 | `modified_at` |
| 43 | `conflict_detected_at` |
| 44 | `record_hash` |
| 45 | `trust_status` |
| 46 | `partial_compatibility` |
| 47 | `attestations` |
| 48 | `attestations_overflow_hash` |
| 49 | `security_attestations` |
| 50 | `security_attestations_overflow_hash` |

**Integrity entry keys:**

| Integer | JSON key |
|---|---|
| 60 | `algorithm` |
| 61 | `key_id` |
| 62 | `public_key` |
| 63 | `content_hash` |
| 64 | `signature` |
| 65 | `signed_fields` |
| 66 | `signed_at` |
| 67 | `signed_at_delta` |
| 68 | `prev_entry_hash` |

**Top-level record keys:**

| Integer | JSON key |
|---|---|
| 70 | `record_type` |
| 71 | `envelope` |
| 72 | `sync` |
| 73 | `privacy` |
| 74 | `integrity` |
| 75 | `anchor` |
| 76 | `payload` |

**Anchor keys:**

| Integer | JSON key |
|---|---|
| 80 | `proof_type` |
| 81 | `root_hash` |
| 82 | `anchored_at` |
| 83 | `chain` |
| 84 | `extension_version` |

**Clock pruned entry keys:**

| Integer | JSON key |
|---|---|
| 90 | `idx` |
| 91 | `device_hash` |
| 92 | `pruned_at` |
| 93 | `record_types_produced` |

**Deletion type (envelope.deletion) keys:**

| Integer | JSON key |
|---|---|
| 95 | `type` |
| 96 | `at` |

**Device index table keys:**

| Integer | JSON key |
|---|---|
| 100 | `deployment_id` |
| 101 | `table_version` |
| 102 | `entries` |
| 103 | `idx` |
| 104 | `device_id` |

**Bundle keys (integrity and audit):**

| Integer | JSON key |
|---|---|
| 110 | `record_id` |
| 111 | `bundle_version` |
| 112 | `entries` |
| 113 | `overflow_hash` |
| 114 | `consent_history` |
| 115 | `consent_history_overflow_hash` |
| 116 | `minimization` |
| 117 | `minimization_overflow_hash` |
| 118 | `changed_by_idx` |
| 119 | `applied_by_idx` |

### 16.3 Flattened structures in CBOR

In the CBOR profile, the `vector_clock` field is encoded as a CBOR array of three-element arrays rather than a map of maps. Each element is `[device_idx: uint, version: uint, last_contributed_at: uint]`. This is the same structure defined in Section 9.1; no conversion is needed.

The `clock_pruned` field is a CBOR array of maps using integer keys 90-93 as defined above.

Attestation entries in `attestations` and `security_attestations` use integer keys for their standard fields. The `x_<vendor>_` extension fields retain string keys.

The `deletion` sub-object in `envelope` uses integer keys 95 and 96.

Payload content uses the domain protocol's own CBOR encoding if defined, or JSON-in-CBOR text string if not.

### 16.4 Decoding to canonical JSON

Before any JCS-based operation (signing input computation, record_hash computation, overflow hash computation, bundle verification), a CBOR-encoded record must be decoded to its canonical JSON representation:

1. Integer map keys are mapped back to their JSON string equivalents per Section 16.2.
2. Raw byte strings for hash values are base64url-encoded and prefixed with `s256:`, `s384:`, etc. as appropriate.
3. Raw byte strings for public keys are prefixed with the algorithm identifier (`ed25519:`, `p256:`, `rsa:`).
4. Raw byte strings for signatures are base64url-encoded.
5. CBOR unsigned integers become JSON numbers.
6. All other CBOR types map to their natural JSON equivalents.

The resulting JSON object is then suitable for JCS canonicalization. Implementations must perform this decoding before any hash or signature operation and must not sign over the CBOR bytes directly.

### 16.5 Wire size comparison

For a typical live medical record (three modifications, 2 KB payload):

| Form | Approximate size |
|---|---|
| JSON (r13 format, full arrays inline) | 15-25 KB |
| JSON (r14 format, detached bundles) | 3-5 KB |
| CBOR (r14 format, detached bundles) | 1.5-2.5 KB |

For a batch of 500 such records: roughly 750 KB to 1.25 MB in CBOR versus 7.5-12.5 MB in the r13 JSON format. This is the practical impact of combining detached bundles with CBOR binary encoding.

---

## 17. Reserved identifiers

**Domain identifiers:** `health`, `learn`, `watch`, `base`, `test`.

**Record type values:** `record`, `revocation_propagation_object`, `deletion_certificate`.

**Anchor field keys:** `proof_type`, `root_hash`, `anchored_at`, `chain`, `extension_version`.

**Algorithm prefix:** `pq_` reserved for post-quantum algorithms.

**Hash value prefixes:** `s256`, `s384`, `s512`, `pq1`.

**Public key prefixes:** `ed25519`, `p256`, `rsa`.

**Scope values:** all values listed in Section 11.1.

**Classification values:** all values listed in Section 11.2.

**`deletion_type` and `revocation_type` values:** all values listed in Sections 13.2 and 13.5.

**Minimization transformation values:** all values listed in Section 11.8.

**CBOR integer key ranges:** 1-199 reserved for base protocol. 200+ available for domain protocols with registry registration. Negative integers reserved for future use.

**Error codes:** all `ERR_` prefixed values listed in Section 19.

---

## 18. Validation

Validation must execute in the following normative pipeline. Stop at the first failure. Acting on record content or advancing receiver-side state before completing all stages is a conformance violation.

**Husk exception.** A propagated consent-revocation husk (empty `integrity`, `payload: {}`, `sync_state: deleted`) is validated against its associated deletion certificate per Section 13.3. Rules 27, 35, and 35a do not apply to verified husks.

**Stage 1: Structural**

1. Syntactically valid JSON (or valid CBOR decoded to JSON per Section 16.4). Total serialized size must not exceed 5 MB (JSON) or 3 MB (CBOR); reject with `ERR_RECORD_SIZE_EXCEEDED` if exceeded.
2. Contains `envelope`, `sync`, `privacy`, `payload`, `integrity` (as `[]` or single-entry array), and `anchor` with exactly the five defined null-valued keys.
3. All required fields present with correct types.
4. `envelope.id` parses per Section 8.2.
5. `envelope.spec_version` is a recognised version string.
6. `envelope.version` equals `pruned_version_sum + sum(all vector_clock entry versions)`.
7. `envelope.created_at` is within seven days of the timestamp in `envelope.id`. Must be at or after protocol epoch (1704067200).
8. `sync.sync_state` is one of the four defined values.
9. `sync.sync_uncertain` is a boolean.
10. `sync.record_hash` equals `s256(JCS({"envelope_hash":s256(JCS(envelope)),"privacy_hash":s256(JCS(privacy)),"payload_hash":s256(JCS(payload)),"active_entry_hash":s256(JCS(active_entry_or_null))}))`.
11. `sync.trust_status` is one of the four defined values.
12. `privacy.classification` is one of the five base values or a domain-registered custom value with `classification_base`.
13. `consent.granted_by` is one of the four defined values.
14. When `granted_by` is `legal_basis`, `legal_basis_reference` is present and non-null.
15. When `consent.granted` is `false` and `record_type` is `record`, `revoked_at` is present.
16. When `granted_by` is `implied` and `subject_present` is `true`: reject with `ERR_IMPLIED_CONSENT_INVALID`.
16a. When `granted_by` is `implied` and `scope` contains any of the five affirmative-only values: reject with `ERR_IMPLIED_CONSENT_AFFIRMATIVE_SCOPE`.
17. `consent.scope` is present and non-null.
18. All scope values are from the defined list or a documented domain extension.
19. `privacy.jurisdiction` is present and non-empty.
20. `vector_clock` contains no more than 128 tuples.
21. `clock_pruned` entries have `idx`, `device_hash`, `pruned_at`. No device index may appear in both `clock_pruned` and `vector_clock`; reject with `ERR_PRUNED_ENTRY_AMBIGUOUS`.
21a. `device_idx` in `envelope` resolves to a known device ID in the device index table or, if the table is unavailable for a cross-deployment record, route to review.

**Stage 2: Integrity, chain head, and signature**

22. `integrity` is present (as `[]` or single-entry array).
23. When non-empty: `signed_fields` must be exactly `["envelope_hash", "privacy_hash", "payload_hash"]`. Reject with `ERR_SIGNED_FIELDS_INVALID` if not.
24. When non-empty: `active_entry.prev_entry_hash` must equal `envelope.integrity_chain_head`. Reject with `ERR_CHAIN_HEAD_MISMATCH` if not.
25. When non-empty: `content_hash` must match `s256(JCS(signing_input))`. Reject with `ERR_CONTENT_HASH_MISMATCH` if not.
26. When non-empty: active signature must be valid and canonical for its algorithm. Reject with `ERR_SIGNATURE_INVALID` or `ERR_SIGNATURE_NONCANONICAL`.
27. When `integrity_required` is `true` and `integrity` is `[]`: reject with `ERR_SIGNATURE_MISSING`. (Does not apply to verified husks.)

**Stage 3: Trust and key checks**

28. Resolve `device_idx`. Verify source component of resolved device ID matches source component of `key_id` in active entry. Reject with `ERR_KEY_SOURCE_MISMATCH` if not.
29. `envelope.record_type` must match top-level `record_type`. On mismatch: treat as RPO, reject with `ERR_RECORD_TYPE_MISMATCH`, increment per-peer misbehavior counter.
30. `trust_status: "invalid"`: reject.
31. For `sensitive_personal`, `medical`, or `minor` with `trust_status: "valid_untrusted"`: route to review without advancing join clock.
32. `must_understand_version` unmet: route to review.

**Stage 4: Consent and deletion**

33. A verified deletion certificate exists for this record ID: reject per Section 13.3.
34. `consent.granted` is `false`, `record_type` is `record`, `sync_state` is not `deleted`: must not be present outside the originating device.
35. `sync_state` is `deleted`: `envelope.deletion` must be populated. Reject with `ERR_DELETION_MARKER_MISSING` if not. (Does not apply to verified husks.)
35a. `integrity_required` must be `true` when classification is `sensitive_personal`, `medical`, or `minor`. Reject with `ERR_CLASSIFICATION_INTEGRITY_MISMATCH` if not. (Does not apply to verified husks.)
36. RPOs must contain required `revocation` fields.
37. RPOs targeting `sensitive_personal`, `medical`, or `minor`: `integrity_required` must be `true`.
38. `deletion_certificate` records must have a verified active integrity entry.
38a. `anchor_required: true` with null anchor in v0.1: route to review with warning.

**Stage 5: Processing constraints**

39. Compute `HMAC-SHA256(key=deployment_secret, data=record_id || device_id_string)` for the current `device_idx` and check against `clock_pruned`. On match with device not in active clock: `sync_uncertain` must be `true`. Unknown deployment secret: route to review.
40. `sync_uncertain: true`: route to uncertainty review queue.
41. Records upgraded to higher sensitivity classification must have an active integrity entry.
42. Most restrictive retention period applies when jurisdictions conflict.
43. Caps: `attestations` 100, `security_attestations` 500, `integrity` 1 (active entry only in live record).
44. Conflict diff entries in audit bundle must not exceed 64 KB each.
45. Payload size must not exceed 10 MB uncompressed. Reject with `ERR_PAYLOAD_SIZE_EXCEEDED`.

After all five stages pass, advance join clock per Section 10.3 rules.

---

## 19. Error codes

| Code | Meaning |
|---|---|
| `ERR_SIGNATURE_INVALID` | Active integrity entry present but signature verification failed |
| `ERR_SIGNATURE_MISSING` | `integrity_required` true but integrity array is empty |
| `ERR_SIGNATURE_NONCANONICAL` | Signature is valid but not in canonical encoding for its algorithm |
| `ERR_SIGNED_FIELDS_INVALID` | `signed_fields` not exactly `["envelope_hash", "privacy_hash", "payload_hash"]` |
| `ERR_CHAIN_HEAD_MISMATCH` | Active entry `prev_entry_hash` does not equal `envelope.integrity_chain_head` |
| `ERR_CONTENT_HASH_MISMATCH` | Active entry `content_hash` does not match computed signing input hash |
| `ERR_OVERFLOW_HASH_MISMATCH` | An overflow hash field does not match the recomputed chain |
| `ERR_KEY_SOURCE_MISMATCH` | Source component of `key_id` does not match resolved device ID source |
| `ERR_RECORD_TYPE_MISMATCH` | Top-level `record_type` does not match `envelope.record_type` |
| `ERR_DELETION_CERT_EXISTS` | Verified deletion certificate exists for this record ID |
| `ERR_CONSENT_SCOPE_DENIED` | Requested operation not in consent scope |
| `ERR_CONSENT_REVOKED` | `consent.granted` is false |
| `ERR_REVOKED_AT_MISSING` | `consent.granted` is false but `revoked_at` is absent |
| `ERR_IMPLIED_CONSENT_INVALID` | `granted_by: "implied"` with `subject_present: true` |
| `ERR_IMPLIED_CONSENT_AFFIRMATIVE_SCOPE` | `granted_by: "implied"` combined with an affirmative-only scope value |
| `ERR_CLOCK_FUTURE` | `envelope.created_at` more than twenty-four hours in the future |
| `ERR_CREATED_AT_SKEW` | `envelope.created_at` differs from ID timestamp by more than seven days |
| `ERR_CREATED_AT_BEFORE_EPOCH` | `envelope.created_at` is before the protocol epoch |
| `ERR_DELETION_MARKER_MISSING` | `sync_state` is `deleted` but `envelope.deletion` is null |
| `ERR_UNSIGNED_DELETION` | Deletion-wins claimed without signed deletion marker |
| `ERR_UNSUPPORTED_SPEC_VERSION` | `spec_version` not recognised |
| `ERR_MUST_UNDERSTAND_UNMET` | `must_understand_version` exceeds receiver's supported version |
| `ERR_ANCHOR_INVALID` | `anchor` has non-null values or extra keys in v0.1 |
| `ERR_VECTOR_CLOCK_OVERSIZE` | `vector_clock` exceeds 128 entries |
| `ERR_CLASSIFICATION_INTEGRITY_MISMATCH` | `integrity_required` false but classification requires it to be true |
| `ERR_SCOPE_FIELD_ABSENT` | `consent.scope` is absent or null |
| `ERR_JURISDICTION_ABSENT` | `jurisdiction` is absent or empty |
| `ERR_VERSION_MISMATCH` | `envelope.version` does not equal the derived value |
| `ERR_TRUST_STATUS_INVALID` | `sync.trust_status` is `invalid` |
| `ERR_REVOCATION_TARGET_MISSING` | RPO lacks required `revocation` fields |
| `ERR_RECORD_HASH_MISMATCH` | `sync.record_hash` does not match computed value |
| `ERR_TOMBSTONE_HASH_INVALID` | Deletion certificate `tombstone_hash` does not match |
| `ERR_SIGNED_AT_INVALID` | `signed_at` outside the valid range |
| `ERR_INTEGRITY_ARRAY_OVERSIZE` | `integrity` field contains more than one entry |
| `ERR_SOURCE_INVALID` | Source identifier has an invalid terminal segment pattern |
| `ERR_WEAK_KEY` | Key does not meet minimum parameters for its algorithm |
| `ERR_CERT_STORE_FULL` | Deletion certificate store has no capacity; retry later |
| `ERR_REVOCATION_QUEUE_FULL` | Pending revocation queue lane is full; retry later |
| `ERR_ANTI_REPLAY_CACHE_FULL` | Anti-replay join clock cache has no capacity for new record IDs; retry later |
| `ERR_PRUNED_ENTRY_AMBIGUOUS` | A device index appears in both `clock_pruned` and `vector_clock` |
| `ERR_PAYLOAD_SIZE_EXCEEDED` | Payload exceeds the 10 MB uncompressed size limit |
| `ERR_RECORD_SIZE_EXCEEDED` | Total record size exceeds the size ceiling |
| `ERR_AUDIT_BUNDLE_SIZE_EXCEEDED` | Audit bundle exceeds the 2 MB size limit |
| `ERR_INTEGRITY_BUNDLE_SIZE_EXCEEDED` | Integrity bundle exceeds the 2 MB size limit |
| `ERR_DEVICE_INDEX_UNRESOLVABLE` | `device_idx` does not resolve in the local device index table |
| `ERR_CBOR_INVALID` | CBOR binary encoding is malformed or fails deterministic encoding rules |

---

## 20. Conformance levels

**Level 1: Producer.** Generates valid DatAfri records including signing where required. Stores integrity bundles and audit bundles locally. Encodes for wire transmission in CBOR binary profile per Section 16.

**Level 2: Producer and consumer.** Also correctly processes incoming records: sync state management, vector clock comparison, consent scope enforcement, deletion certificate verification (now as standard record validation), RPO handling with segregated queue lanes, deprecated device detection, independent `sync_uncertain` and `trust_status` computation with forwarding rules enforced, five-stage validation pipeline, join clock persistence for sensitive records, pruning and chain-extension adoption, canonical signature enforcement, review queue lane segregation with misbehavior throttling, husk validation against deletion certificates, integrity bundle and audit bundle serving and request handling, device index table management and exchange.

Level 2 conformance requires a `DATAFRI-CONFORMANCE.md` declaring: record types implemented; autoresolution rule per record type; key management approach; device index table management; uncertainty and conflict review queue lane capacities and misbehavior throttle threshold; trusted and untrusted revocation queue lane capacities and per-issuer limits; error code handling; algorithm deprecation grace period policy; receiver-side store capacity policies including anti-replay cache capacity; store-and-forward certificate bundle support; join clock persistence mechanism; deployment secret management for `clock_pruned` device hashes; integrity bundle and audit bundle serving policy.

**Receiver-side stores.** All stores (anti-replay join clock cache, deletion certificate store, pending revocation queues, review queues) must declare capacity and apply backpressure via error codes rather than silent drops. Minimum anti-replay cache capacity for Level 2: 100,000 record IDs for sensitive classifications.

---

## 21. Extension mechanism

**Domain extensions** define the contents of the `payload` field. To publish a conformant domain extension: reserve a domain identifier; define payload structure; define privacy defaults; define autoresolution rule for each record type (mandatory for `medical` and `minor`); document mappings to existing standards; register custom classification values with `classification_base`; register additional `applicable_laws` identifiers; register CBOR integer key ranges starting from 200; publish under CC BY 4.0 or compatible licence. Extensions may elevate integrity requirements; they may not relax them.

**Anchoring extensions** will use the reserved `anchor` field. Must not contain PII or domain payload data. Must be self-verifying against external sources.

**Application extensions** use the `x_<vendor>_` prefix in `sync` or `payload` only.

---

## 22. Known limitations and v1.0 requirements

**v1.0 hard requirements:**

- **Test vectors, JSON Schema, and CBOR schema.** Conformance blockers.
- **Merkle accumulation for deletion certificates.** Planned for the Anchor extension.
- **Key revocation mechanism.** `key_revocation_attestation` is an interim measure; strippable from unsigned sync.
- **Out-of-band trust registry.** `valid_trusted` depends on an undefined registry.
- **Subject key registry.** Subject-initiated revocations from third-party facilities route to review.
- **Post-quantum anchoring for long-retention records.** `medical` and `minor` records with `retention_days` exceeding 3,650 need PQ timestamping via the Anchor extension.
- **RPO permanence and privacy resolution.** Legal review required before claiming full Malabo compliance.
- **Formal `spec_version` migration format.** Re-wrapping path must be specified.
- **Device hash salt policy.** Formal per-deployment secret rotation and cross-deployment governance.
- **Per-device clock counter binding.** Vector clock counters are not cryptographically co-signed per device. Trust-gate mitigation is operational but the structural gap requires per-device co-signing at v1.0.
- **Device index table federation.** Cross-deployment record processing requires resolving foreign device indices; formal federation model is deferred to v1.0.

**Known limitations:**

- Rollback to an earlier integrity state is mitigated by the join clock for parties who have seen the later version. Full protection requires the Anchor extension.
- Chain-of-custody (identity of original signers) is verifiable to first-time receivers through `integrity_chain_head` binding. For evicted entries, full re-verification requires the integrity bundle.
- Deletion is irreversible among conforming nodes. Off-protocol retained copies are not bound.
- The permanent metadata graph: purged tombstones still carry vector clock device indices, `clock_pruned` hashes, `key_id` source components and public keys in the integrity bundle, and `changed_by_idx` values in audit bundles. For rare-condition subjects this may be re-identifying.
- `clock_pruned` device hashes use HMAC keyed on a per-deployment secret. Deployment secret compromise enables participation confirmation for that deployment's records.
- `key_revocation_attestation` is strippable. Real revocation requires the v1.0 registry.
- Deletion certificate propagation depends on peer availability. Store-and-forward reduces but does not eliminate partition risk.
- Audit bundle `consent_history` overflow loses old entry content. Jurisdictions requiring full historical consent text must retain audit bundles externally.
- `expires_at` enforcement depends on wall-clock time; lagging device clocks may continue using expired data.
- Deletion authority blast radius for a compromised trusted key: `consent_expired` and `guardian_withdrawal` certificates for any observed record (condition 2 alone). `consent_revoked` and `subject_request` additionally require a traceable RPO. Admin types require condition 3.

---

## 23. References

- African Union. *Convention on Cyber Security and Personal Data Protection (Malabo Convention)*. Adopted 27 June 2014; in force 8 June 2023.
- HL7 International. *FHIR Release 4 (v4.0.1)*. 2019. https://hl7.org/fhir/R4/
- IEEE. *9274.1.1-2023, Experience API (xAPI)*. 2023.
- 1EdTech Consortium. *Caliper Analytics Specification v1.2*. 2020.
- IETF RFC 4648. *The Base16, Base32, and Base64 Data Encodings*.
- IETF RFC 6902. *JavaScript Object Notation (JSON) Patch*.
- IETF RFC 7049. *Concise Binary Object Representation (CBOR)*.
- IETF RFC 8032. *Edwards-Curve Digital Signature Algorithm (EdDSA)*.
- IETF RFC 8259. *The JavaScript Object Notation (JSON) Data Interchange Format*.
- IETF RFC 8785. *JSON Canonicalization Scheme (JCS)*.
- IETF RFC 8949. *Concise Binary Object Representation (CBOR)* (STD 94).
- ISO 3166-1. *Codes for the representation of names of countries and their subdivisions*.
- WHO Regional Office for Africa. *Technical Guidelines for Integrated Disease Surveillance and Response in the African Region, Third Edition*. 2019.

---

## 24. Changelog

**v0.1**: initial public draft.

The protocol was developed with input from an internal adversarial review and eleven rounds of independent external review before publication, followed by a structured optimization pass. The changelog preserves this attribution for institutional evaluation of the review process.

Core primitives: offline-generatable record identity with 64-bit entropy; two-part envelope/sync structure separating signed causal content from unsigned mutable receiver state; Malabo Convention-aligned privacy declaration with detachable audit bundles; hash-chained signing history in a detachable integrity bundle with only the active entry carried inline; typed anchor placeholder with self-verification constraint; two-layer deletion with signed tombstones and deletion certificates as first-class DatAfri records; zombie prevention via per-session certificate exchange; revocation propagation objects as permanent signed records with segregated queue lanes.

Security properties: `record_type` in both unsigned routing field and signed envelope with mismatch detection; signed `envelope.deletion` as authoritative deletion artifact; `must_understand_version` in signed envelope; `anchor_required` in signed envelope; signing input defined as hash-tree of component blocks (not full-block JCS) for fast signing and verification; `content_hash` per integrity entry; `integrity_chain_head` in signed envelope binding the active signature to the entire prior chain; anti-replay keyed on per-record join clock with chain-extension and pruning adoption; join clock advanced only after full validation and only from `valid_trusted` sources for sensitive records; per-record join clock size cap; RPO authority conditions matching deletion certificate provable-authority conditions; segregated revocation queue lanes with per-issuer limits; review queues with lane segregation and misbehavior throttling; canonical signature requirement; consent-revocation tombstone construction defined normatively; `consent_revoked` and `subject_request` deletion authority requires traceable RPO; `identifiability: anonymous` definition tightened; `implied` consent prohibited from affirmative-only scopes; protocol epoch lower bound; record size ceilings; `security_attestations` capped; `key_revocation_attestation` without `signed_at` carve-out.

Performance profile: hash-tree signing input (5-10x faster sign/verify vs full-block JCS); active-only integrity inline (10-12 KB to ~600 bytes per record for signing overhead); detached audit trails (privacy block drops from up to 15 KB to ~300 bytes); deletion certificates as standard records (no separate schema); compact vector clock as indexed tuples with device index table; compact hash encoding (`s256:<base64url>` at 48 chars vs `sha256:<hex>` at 71 chars); compact public key encoding (44 chars for Ed25519 vs 88 chars SPKI-wrapped); relative timestamp deltas in integrity bundles; CBOR binary wire profile with integer map keys (40-50% size reduction vs JSON); live record wire size for typical medical record: 1.5-2.5 KB CBOR vs 15-25 KB in prior JSON format.

*From ninth external review (security hardening):* `integrity_chain_head` added; join clock trust gate and size cap; consent-revocation tombstone construction normative; deletion authority condition 2 tightened; `clock_pruned` hash unified to per-deployment secret; review queue lane segregation; canonical signature requirement; `key_revocation_attestation` `signed_at` carve-out removed; `security_attestations` capped; `identifiability: anonymous` definition tightened; tombstone husks use `pseudonymized`; `implied` consent affirmative scope prohibition; protocol epoch lower bound; `anchor_required: true` with null anchor defined as review routing; pipeline ordering made explicit.

*From optimization pass:* Signing input changed from full-block JCS to hash-tree of component hashes; integrity array changed from full history inline to single active entry inline with detachable integrity bundle; `consent_history` and `minimization` detached from live privacy block into detachable audit bundle; deletion certificates changed from separate schema to standard DatAfri records with `record_type: "deletion_certificate"`; vector clock changed from named-key JSON object to indexed tuple array using device index table; hash encoding changed from `sha256:<hex>` to `s256:<base64url>`; public key encoding changed from SPKI-wrapped base64 to algorithm-prefixed raw bytes; relative `signed_at_delta` timestamps in integrity bundles; `signed_fields` updated to `["envelope_hash", "privacy_hash", "payload_hash"]`; CBOR binary wire profile defined in Section 16 with integer map keys and flattened structures; record_hash definition updated to include `active_entry_hash`; `ERR_INTEGRITY_CHAIN_BROKEN` retired (full chain validation moved to bundle verification); `ERR_AUDIT_BUNDLE_SIZE_EXCEEDED`, `ERR_INTEGRITY_BUNDLE_SIZE_EXCEEDED`, `ERR_DEVICE_INDEX_UNRESOLVABLE`, `ERR_CBOR_INVALID` added; `ERR_INTEGRITY_ARRAY_OVERSIZE` redefined to flag more than one inline entry; record size ceilings revised downward given detached bundles; RFC 4648, RFC 7049, RFC 8949 added to references.
