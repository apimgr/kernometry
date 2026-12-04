# Kernometry Implementation Plan

## Authority and scope

Implement the entire mandatory AI.md project baseline and this project's custom contracts in SPEC.md. AI.md is the source of truth for all template behavior; this plan adds the Kernometry feature sequence and never skips an AI.md requirement. IDEA.md defines product behavior. SPEC.md defines the additional system inventory, deduplication, deletion, and aggregation contracts.

This request establishes the plan only. No application code, build, test, lint, formatter, or commit work is part of this planning change.

## Dependency-resolved implementation sequence

1. **Project contract and scope:** keep IDEA.md aligned with AI.md; approve the inventory fields, privacy boundary, API surface, and retention semantics in SPEC.md. Required before implementation because the AI template does not define these feature contracts.
2. **Template foundation:** establish all required project files, layout, variables, and the mandatory first-run, configuration, CLI, and server foundations from AI.md PARTS 0–7. Required before any feature code.
3. **Server foundation:** implement the server CLI, error handling, caching, database, security, logging, and configuration in AI.md PARTS 8–12. These provide the persistence, owner, secret, and request controls needed by inventory features.
4. **API contract implementation:** implement health/versioning and the API structure from PARTS 13–14, then the Kernometry report, owner-system, deletion, and aggregate routes from SPEC.md using those baseline rules.
5. **Inventory lifecycle:** implement normalized data collection, stable device identity, deduplication, stale status, deletion tombstones, anonymous retained contributions, and aggregate-threshold rules. This depends on the database, auth, and API foundation.
6. **Remaining server capabilities:** complete every applicable mandatory and selected optional capability in PARTS 15–24, including the web presentation of public statistics under PART 16. Decide each optional capability only as AI.md permits.
7. **Build and delivery:** implement all required Makefile, Docker, and CI/CD contracts in PARTS 25–27 after the application structure and runtime interfaces are stable.
8. **Quality and distribution:** implement all mandatory tests, development workflows, documentation, localization/accessibility, and overlay-network requirements in PARTS 28–31.
9. **Client completion:** implement the mandatory CLI and TUI in PART 32 against the completed API: first-run consent and owner-token acquisition, protected local credential config, platform collectors, report/list/detail/delete actions, and public statistics. Build the GUI only if the AI.md capability-selection rules activate it.
10. **Final compliance:** run the complete AI.md FINAL checkpoint and the project verification commands after all implementation stages. Fix every discrepancy before calling the project complete.

No stage may waive an AI.md mandatory feature. Within each stage, finish and verify one feature before moving to the next as AI.md requires.

## Detailed work plan

### A. Contract and privacy

- Keep exactly the required IDEA.md top-level sections and preserve AI.md project-variable rules.
- Treat owner identity and tokens using AI.md PART 8. The CLI's no-token path uses the existing explicit primary-token issuance API.
- Treat `system_spec_contribution` as the declared retained resource kind and implement AI.md PART 11 owner deletion semantics.
- Keep private owner/system identity data and per-device records server-side, encrypt sensitive payloads with AI.md `enc:v1:` rules, and require encrypted database storage for database files, mirrors, and journals. Keep all such values outside public output.
- Preserve the distinction between anonymized public specifications and the private, linkable device digest required to enforce deduplication and deletion blocks.
- Implement the full route contract and client behavior from SPEC.md without inventing aliases or alternate auth.

### B. Mandatory application baseline

- Bootstrap the exact project structure, server/client binaries, configs, defaults, and zero-configuration first run required by AI.md.
- Implement every server requirement in PARTS 0–31, including the mandatory health/version, security, config, API, web, database, rate limits, logging/audit, service, container, CI, tests, docs, i18n/a11y, and overlay-network behaviors.
- Determine each optional AI.md capability at its designated selection point; do not activate or omit it based on assumptions outside those rules.

### C. Product server features

- Add validated normalized system reports and opaque system IDs with per-owner access checks. Store per-device reports and digests encrypted at rest, keep only the private keyed dedup index needed for lookup, and decrypt only in server memory for authorized operations and aggregation.
- Enforce one active row per device digest, update that row on repeat reports, mark systems stale at the SPEC.md threshold, and retain no report timeline.
- Implement deletion as one atomic lifecycle change: retain the final normalized contribution under a new anonymous owner reference, remove the active system record, and persist a digest-only tombstone.
- Apply the same retained-resource and tombstone semantics to operator-driven AI.md owner data deletion.
- Publish only AI.md-compliant API responses and thresholded aggregate distributions; test unauthorized access, scope failures, report validation, duplicate updates, tombstones, retention, stale systems, and suppression below the minimum cohort.

### D. Cross-platform CLI and reporting

- Implement Linux distribution/version probes; Windows product/version probes; macOS product/version probes; and BSD variant/version probes using documented, unprivileged platform interfaces.
- Implement CPU family/model and architecture, core/thread counts, normalized frequency ranges, memory, graphics, storage, and virtualization collectors from SPEC.md. Use explicit allowlists and skip unavailable values.
- Verify that no collector returns hostnames, usernames, paths, serials, raw UUIDs, network identifiers, process lists, or installed application lists.
- Implement the first-run consent and owner-token acquisition flow, secure config storage, report heartbeat/change behavior, system listing/detail/deletion, and all matching TUI views required by PART 32.
- Verify deduplication across supported OSes on the same hardware, reinstallation with stable firmware UUID, fallback identity persistence, duplicate firmware UUID behavior, and deleted-device rejection.

### E. Public aggregation, docs, and release

- Provide public statistics only as per-field aggregates; suppress every category below five and avoid cross-field combinations.
- Keep active counts separate from historical retained contributions and ensure system deletion immediately changes only the active count.
- Document collected fields, omissions, consent, deduplication limits, tombstones, retention, and the distinction between public anonymization and the private pseudonymous device digest.
- Finish AI.md documentation, examples, localization, accessibility, security, container, CI, and release requirements. Confirm no documentation exposes real credentials or raw device identifiers.

## Verification gates

- Follow AI.md's verification protocol and global project instructions for every implementation stage.
- For schema changes, verify database creation and upgrades against real database copies without destructive schema operations.
- For API and privacy behavior, verify both allowed and denied paths, exact response formats, non-disclosure, transaction atomicity, and aggregate thresholds.
- For the client, build and exercise each required command and TUI view on the available platform; cross-platform probes require platform-native CI or isolated test hosts for Linux, Windows, macOS, and BSD.
- Complete all local AI.md test/lint gates and the FINAL checkpoint before considering the implementation complete.
