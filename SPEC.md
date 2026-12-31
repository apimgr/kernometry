# Kernometry Feature Contracts

This file defines technical contracts for the product features that AI.md does not specify. It adds to AI.md and never waives or weakens any mandatory AI.md requirement. AI.md remains authoritative for the server baseline, owner-token model, API conventions, security, configuration, build, client, tests, documentation, and all other implementation rules.

## Private storage and encryption

- Owner associations, per-device inventory records, device identifiers, and deletion tombstones remain strictly server-side. They are separate from public system-specification aggregates and are never returned by public pages or APIs.
- Keep the database, SQLite mirror, journals, and other database files on encrypted storage, following AI.md PART 11's database-at-rest rule. Do not add application-level database-page encryption; AI.md assigns that to the operating system or managed storage layer.
- Encrypt sensitive per-device payloads and stored device digests with AI.md's `enc:v1:` AES-256-GCM format using `server.security.encryption_key`. Decrypt only in server memory for authorized owner operations, deduplication, and aggregate computation. The existing AI.md encryption-key rotation must re-encrypt these values.
- For indexed deduplication, store a private HMAC-SHA-256 lookup value derived from `app_secrets.installation_secret` and the client digest. This value is never returned or logged and is protected by the encrypted database storage. Keep the encrypted client digest so the lookup value can be rebuilt during the AI.md installation-secret rotation; rebuild the index transactionally before the new key becomes authoritative.
- Encrypt retained anonymous per-device contributions at rest as well. Their payload has no device digest, active system ID, or former owner mapping.
- Database copies and backups remain sensitive runtime data and follow the storage and backup protections in AI.md. Never export per-device identifiers or plaintext report payloads through a public endpoint.

## System identity and deduplication

- A system is identified for deduplication by a 32-byte SHA-256 digest rendered as 64 lowercase hexadecimal characters. Compute it client-side as SHA-256 of the domain separator `kernometry:device:v1\0` followed by the canonical 16-byte platform firmware UUID.
- Read only an unprivileged, stable system or board UUID exposed by the operating system. Normalize the UUID to 16 bytes. Treat absent, malformed, all-zero, and all-`ff` values as unavailable. Never use a serial number, MAC address, IP address, hostname, username, or network identifier as an identity source.
- The raw UUID never leaves the client and is never persisted by Kernometry. The server receives only the digest, stores it encrypted in private system-identity state, and never includes it in a report response, audit event, application log, export, or public aggregate.
- When no stable firmware UUID is available, generate a cryptographically random 32-byte identity and persist it in the CLI's private configuration. It survives ordinary CLI upgrades and reports while that configuration survives. If the configuration is lost, or an OS installation cannot access a common firmware UUID, cross-installation deduplication cannot be guaranteed; do not infer identity from approximate hardware specifications.
- An active digest is unique. A report with an existing active digest updates that system's current snapshot rather than creating a duplicate. If the reporter has obtained a new owner token after losing local configuration, the matching active system is rebound to the new anonymous owner; the previous owner can no longer access it. A matching deleted digest is never rebound or reactivated.
- A deleted-device tombstone retains only the digest and deletion state, with no owner reference, report fields, IP address, or timestamp. Tombstones do not expire. This is the minimum retained state required to guarantee that a deleted system cannot report again under the same stable identity.
- Firmware UUIDs can be absent, duplicated by defective or cloned firmware, or changed by hardware replacement. Do not merge systems using approximate hardware profiles. Document that these cases can defeat automatic deduplication or cause cloned identifiers to collide.

## Inventory report contract

- The server accepts only a versioned, allowlisted inventory document. Unknown fields, raw identifiers, and arbitrary free-form values are rejected or discarded according to AI.md validation conventions; they are never persisted or logged.
- Normalize the platform tree as `platform`, optional `variant` (for example a Linux distribution or BSD family), `version`, and `architecture`. Linux reports a distribution; Windows and macOS report their product version; BSD reports its BSD variant and version.
- Normalize CPU as vendor, family, model, architecture, physical-core count, logical-thread count, and frequency range. Do not include per-core runtime samples.
- Normalize memory as installed capacity, memory type, and speed range where available. Do not report memory contents.
- Normalize graphics as vendor, model, integrated/discrete class, and dedicated-memory capacity where available. Normalize driver version to its major release only.
- Normalize storage as device count, media type, and capacity buckets. Do not include volume labels, mount paths, filesystem paths, serials, or exact device models.
- Other approved facts may include virtualization class and byte order. Do not add software inventories, process lists, user data, network facts, or sensor streams without a later product-spec change.
- Collect on the first consented report, after a material OS or hardware change, and on a 30-day heartbeat. The latest accepted report replaces the current snapshot; the service does not keep a per-device timeline.
- Mark a system active when it has reported within the last 90 days. Stale systems leave active statistics but their last snapshot remains private until deletion or the AI.md retention policy handles it.

## Owner and client behavior

- The CLI uses the AI.md owner-token model and standard primary issuance route `POST /api/{api_version}/server/preferences/tokens/primary`. If no owner token is configured, it explicitly requests one and stores the returned credential using the client configuration protections required by AI.md. Do not mint tokens during a read or silently replace a configured token that fails authentication.
- The first-run flow explains the inventory fields, the persistent pseudonymous deduplication key, the aggregate-publication purpose, and the report/delete behavior; it requires explicit consent before sending a report.
- The CLI supports reporting, listing active systems, inspecting one owned system, and deleting one owned system. The full-screen TUI exposes the same server-backed actions required by AI.md PART 32. An optional GUI is in scope only if AI.md's project-level capability selection builds it.
- Owner tokens authorize only records belonging to their owner under AI.md's ownership and token-scope rules. A primary owner token can manage its systems; a linked `read-write` token may perform permitted system writes and deletion. A `read` token cannot report or delete.
- A configured invalid or revoked token produces the AI.md authentication error behavior and a clear CLI instruction. The client does not silently create another owner in response to an authentication failure.

## System lifecycle and deletion

- `POST /api/{api_version}/systems` requires an owner token and accepts `{ "device_key": "<64 lowercase hex characters>", "report": { ... } }`. It creates a system or updates the active row for that digest. It returns the AI.md success envelope with an opaque `system_id` and normalized summary; it never returns the device key.
- `GET /api/{api_version}/systems` and `GET /api/{api_version}/systems/{system_id}` require an owner token and return only active systems owned by the authenticated owner. A system rebound by a matching digest is no longer visible to its previous owner.
- `DELETE /api/{api_version}/systems/{system_id}` requires write scope and verifies ownership. In one transaction it converts the latest normalized snapshot into a `system_spec_contribution`, replaces its owner reference with a new random anonymous ID as required by AI.md PART 11 retention rules, removes the active system row, and inserts a permanent tombstone for its digest. The contribution contains no digest, system ID, former owner ID, exact deletion time, or network metadata. The owner's token remains usable for other systems.
- A later report matching a tombstone is rejected with HTTP 410 and the AI.md error response format. It does not create a new owner-linked system or change the retained contribution.
- AI.md owner data deletion applies the same project-retention declaration: `system_spec_contribution` rows are retained and anonymized as AI.md requires; active system records and their owner/token records are deleted; tombstones for those systems remain without an owner mapping so those devices cannot report again.
- Deleting a system reduces active system counts immediately. Its anonymous contribution remains eligible for historical aggregates. A later owner deletion does not restore the system or remove its tombstone.

## Public aggregation

- `GET /api/{api_version}/system-statistics` is public and contains only normalized per-field counts and distributions. It never returns system IDs, owner IDs, tokens, device keys, report rows, exact timestamps, or cross-field combinations.
- Include an aggregate category only when at least five active systems or retained contributions support it. Apply the threshold independently to each emitted category and field; omit rare categories rather than returning a count below five.
- Public web pages use this same aggregate data. No public search, filter, or detail route may reveal an individual system or bypass the threshold.
- Public aggregate count fields distinguish active systems from retained historical contributions. Deleted systems are excluded from active counts but remain eligible for historical distributions.

## Route behavior and error handling

- The route inventory in IDEA.md is the product-facing route list. These contracts use AI.md route naming, auth, JSON envelope, request-ID, rate-limit, and RFC 7807 error requirements.
- All system IDs are opaque, non-sequential identifiers. Ownership checks are performed for every list, detail, update, and deletion operation.
- Validation failures, insufficient scope, missing systems, and deleted-device submissions follow AI.md status and error-body conventions. Do not expose whether another owner's system or a tombstone exists to an unauthorized caller.

## App reset

app_reset: true
set_by: specification
