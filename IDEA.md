## Project description

Kernometry is a public, cross-platform system inventory and counting service inspired by LinuxCounter. Its CLI reports normalized hardware and operating-system specifications for Linux, Windows, macOS, and BSD systems. The service keeps owner identifiers and per-device records strictly on the server, separate from public system specifications, and publishes only privacy-protected aggregate statistics. People can compare systems in use without public access to private identifiers or individual device records.

## Project variables

project_name: kernometry
project_org: apimgr
internal_name: kernometry
internal_org: apimgr
owner_token_cookie_suffix: qeqssfbk

## Business logic

### Product scope & non-goals

- Ship a CLI that collects and reports system specifications for Linux, Windows, macOS, and BSD.
- Represent operating systems hierarchically: Linux > distribution > version; Windows > version; macOS > version; BSD > variant > version. Preserve additional vendor or release levels when a platform needs them.
- Represent processors by CPU > family > model, with additional non-identifying specification fields such as architecture, core/thread counts, and normalized frequency ranges.
- Collect useful system specifications such as memory capacity and type, graphics vendor/model and memory capacity, storage type and capacity, and virtualization status. Normalize values to product-defined categories rather than accepting arbitrary host text.
- Do not collect names or contact details, hostnames, usernames, file paths, process or application lists, network addresses, MAC addresses, Wi-Fi names, hardware serial numbers, or raw firmware UUIDs.
- Ask for explicit consent before the CLI's first report. The reporter can later list and delete systems it controls.
- If the CLI has no owner API token configured, it obtains a primary owner token from the server through the existing owner-token issuance flow. Owners are anonymous credential holders; the product has no user profiles, login accounts, or email identities.
- Deduplicate repeat reports for the same machine. Prefer a stable, non-serial firmware UUID where the platform exposes one; otherwise use a random local identity that persists in the CLI configuration. Cross-installation deduplication is best-effort when a stable identifier is unavailable.
- Deleting a system removes it from the active inventory and prevents further reports under its retained device identity. Its final normalized specifications remain only as an anonymous statistical contribution, with no link to its owner or device identity.
- Keep owner identifiers, deduplication identifiers, tombstones, and per-device records strictly server-side in the database. They are separate from the system specifications published as aggregates and must remain encrypted at rest under the storage protections defined by AI.md.
- Retain the resource kind `system_spec_contribution` for public statistical history because deletion must preserve anonymous specifications. This kind is retained without device identity or a mapping to its former owner, consistent with AI.md PART 11 data-deletion rules.
- Public pages and API responses expose aggregate counts and distributions only. Suppress any published category with fewer than five contributing systems and do not publish per-system records or combinations that could isolate a device.
- Public statistics describe active systems separately from retained historical specification contributions. Deleting a system reduces active counts; its anonymous contribution remains in historical aggregates.
- No account-based social features, user directory, or public device profiles.

### Roles & permissions

- **Reporter:** a person using the CLI to submit specifications and manage the systems associated with their anonymous owner token.
- **Public visitor:** may view published aggregate statistics, but cannot view or change individual system records.
- **Service operator:** manages the service under the operator capabilities defined by AI.md. Operator access does not make per-system reports public.

### Data model & sensitivity

- **System:** a private, server-side active machine record containing its opaque system ID, owner association, current normalized specification report, and device-deduplication identifier. It is never exposed as an individual public record and is encrypted at rest.
- **System specification report:** normalized platform, distribution or variant, version, architecture, CPU family/model, memory, graphics, storage, and other approved hardware specifications. The report contains no user-provided identity fields or raw hardware identifiers.
- **Anonymous specification contribution:** retained final specifications from a deleted system. It has no device key or mapping to the former owner; it may contribute to historical aggregate statistics. It remains separate from private identifiers and is never published as an individual record.
- **Deleted-device tombstone:** a private, stable identifier used only by the server to reject later reports from a deleted system. It is encrypted at rest, is not part of a specification contribution, and is never exposed in public output. Because deduplication and permanent deletion blocking require continuity, it is a linkable pseudonymous device reference; the service must not describe it as fully anonymous.
- **Owner API token:** the AI.md-defined `own_` credential used by the CLI to access owner-controlled system records. It is sensitive authentication data and is never shown in logs or public responses.
- System specifications can be identifying when combined, even without personal fields. Public output therefore uses aggregates with a minimum cohort of five and never exposes individual rows.

### Trust boundaries & external services

- The CLI runs on an untrusted host and its hardware probes may be unavailable, inaccurate, or manipulated. The server validates and normalizes every submitted field.
- The device-deduplication key is computed locally from a supported stable firmware UUID and is sent instead of the raw UUID. It is a persistent pseudonym for deduplication and deletion blocking, not a user identity. If no stable firmware UUID is available, a random local key supports deduplication only while that key is preserved.
- The server is trusted to protect owner records, tokens, per-device reports, device-deduplication identifiers, and tombstones in encrypted database storage. None of those values is included in public statistics.
- Database files and their runtime storage remain on encrypted storage as required by AI.md; private per-device data is additionally encrypted at rest according to AI.md's sensitive-data rules.
- The public aggregation surface is a separate trust boundary: only thresholded aggregate results may cross it; per-system reports and stable identifiers may not.
- No external data services have been selected.

### API routes

| Method and path | Auth | Request | Purpose and response |
|---|---|---|---|
| `POST /api/{api_version}/systems` | Owner token | Device key and normalized system report | Create or update the caller's system report; returns the system ID and normalized report summary. A deleted device identity is rejected. |
| `GET /api/{api_version}/systems` | Owner token | None | List the caller's active systems and their summaries. |
| `GET /api/{api_version}/systems/{system_id}` | Owner token | System ID in path | Read one active system controlled by the caller. |
| `DELETE /api/{api_version}/systems/{system_id}` | Owner token with write scope | System ID in path | Remove one active system, retain its final anonymous specification contribution, and block later reports from its device identity. |
| `GET /api/{api_version}/system-statistics` | None | None | Return thresholded aggregate statistics for active systems and retained anonymous contributions; never return per-system data. |
