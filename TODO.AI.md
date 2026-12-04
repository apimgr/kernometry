# Kernometry Implementation Backlog

## Dependency order

1. Finalize the product/API/privacy contract in IDEA.md and SPEC.md before implementation.
2. Build the mandatory AI.md foundation and server persistence/auth before inventory routes.
3. Build inventory routes before the CLI report workflow and public statistics surfaces.
4. Complete every mandatory AI.md PART and verify the FINAL checkpoint before completion.

## Tasks

- [ ] Implement the project foundation and every AI.md requirement in PARTS 0–7, including the required structure, server/client setup, configuration, and first-run foundations.
- [ ] Implement the server CLI and baseline error handling, caching, database, security, logging, and configuration from AI.md PARTS 8–12; require encrypted storage for database files, mirrors, and journals.
- [ ] Implement AI.md health/version and API requirements in PARTS 13–14, plus the SPEC.md system-report, owner-system, deletion, and public-statistics route contracts.
- [ ] Implement normalized inventory persistence with AI.md `enc:v1:` encryption for sensitive per-device payloads and digests, a private keyed dedup index, stale status, anonymous retained contributions, permanent deletion tombstones, and AI.md owner-data deletion behavior.
- [ ] Implement every applicable mandatory and selected optional server capability in AI.md PARTS 15–24, including public aggregate pages and privacy-safe output.
- [ ] Implement all required build, container, and CI/CD behavior from AI.md PARTS 25–27.
- [ ] Implement required tests, documentation, localization/accessibility, and overlay-network behavior from AI.md PARTS 28–31.
- [ ] Implement the mandatory PART 32 client: first-run consent, primary owner-token acquisition when missing, protected local credential storage, Linux/Windows/macOS/BSD inventory probes, report/list/detail/delete commands, and matching TUI views.
- [ ] Complete all AI.md FINAL checkpoint items and run the full required verification after integration.
