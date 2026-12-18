# Changelog

All notable changes to QBit Webhooks are documented in this file.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Fixed
- The System Health widget no longer ties its permission to QQQ's `health_check` table when the hosting instance does not define it (no health monitoring metadata); it falls back to the webhooks permissions, so listing all permissions no longer throws a NullPointerException. With `health_check` present it still follows that table's read permission.
- QBit metadata now reads the Maven artifact version from a filtered resource, keeping snapshot and release versions in sync with the help bundle.

### Added
- Central `webhooks.endpoint.<id>` and `webhooks.dispatcher` dependency checks, every 300 seconds, using persisted endpoint health and outbox age.
- A native home status line linking to the webhooks checks in System Health.
- Complete host-neutral in-app help bundle for Webhooks, with live metadata references and a `HelpBundleAssertions` coverage test including the optional ESB process.
- Foreign keys between all five tables in `docs/ddl/webhooks-postgres.sql`, named `fk_<table>_<column>`: an endpoint's secrets and subscriptions are deleted with it (CASCADE), deliveries and attempts keep their endpoint (RESTRICT: cancel and Delete Deliveries before deleting an endpoint with history), a delivery outlives its subscription (SET NULL) and attempts go with their delivery (CASCADE). New index `webhooks_delivery_subscription_ix`.
- `docs/ddl/webhooks-foreign-keys-upgrade.sql` for existing databases: records orphan rows in `qqq_fk_quarantine` (nulls nullable references, deletes rows with a missing required parent and keeps them as JSON), replaces the NO ACTION endpoint keys, and is idempotent.
- `ForeignKeyGuardrailTest` applies the DDL to PostgreSQL 17 (Testcontainers) and fails when a join or table possible-value field between webhooks tables has no foreign key.
- Every table explains itself: a help bundle (`help/qbit-webhooks.yaml`, QQQ help-bundle format) says what each `webhooks_*` table is for and how its rows get created, including where event types come from. It shows on the table screen and when the table is empty. Registered through QQQ `HelpBundles`, with inline empty-state help retained for hosts without `helpContent`; a host's own help is kept.
- A Setup card on the Webhooks home lists event types, encryption key, endpoints, signing secrets and subscriptions with their state and the next step.
- `WebhooksTablesGuardrailTest` (each table is used at runtime, seeded or explained, and has help) and a test that a previous secret stops signing at its Signs Until date even before the maintenance job retires it.
- Nothing is seeded, deliberately: the tables hold the owner's receivers and secrets, or logs.

### Removed
- The home's separate endpoint-health attention tile, list and diagnostic queries; endpoint state, alerts and Send Test Event remain unchanged.

### Changed
- Build the local 1.0.0-RC.10 candidate against QQQ 4.3.0-RC.1 with `qbit-build-parent` 3.0.0-RC.1. Publishing remains disabled.
- Exercise connection timeouts with a local test socket so the result does not depend on network routing.
- Pin QQQ to 4.1.0-RC.8 for the released central health API.
- Pin QQQ to 4.1.0-RC.7 and use its help-bundle parser, registry and guarded startup synchronization. Hosts can override bundle text with a `HOST` bundle.
- Require QQQ 4.1.0-RC.5 and use its webhook signer, verifier, secret and verification exception (QRun-IO/qqq#1160, F11). Removed the internal signing package; Java consumers must import `com.kingsrook.qqq.backend.core.utils.webhooks` instead.
- Signing wire format, timestamp tolerance, rotation, endpoint management, encrypted secret storage and delivery behavior are unchanged.

## [1.0.0] - not yet released

A rebuild of the qbit on QQQ 4.1 (design: QRun-IO/qqq#1105, docs/DESIGN.md). Breaking: see docs/migration-0.x-to-1.0.md.

### Added
- **Signing:**
  - Standard Webhooks signing (`webhook-id`, `webhook-timestamp`, `webhook-signature: v1,...`, `webhook-attempt`).
  - Per-endpoint secrets, stored encrypted (AES-256-GCM) or as environment references; rotation with an overlap; an admin-only secret value widget.
- **SSRF-safe sending:**
  - Private, loopback, link-local and metadata ranges are blocked.
  - DNS is resolved once and the connection pinned; redirects are not followed.
  - TLS 1.2+, connect, read and total timeouts, and a response size cap.
  - An admin-only internal allowlist per endpoint.
- **Event sources:**
  - Delete events.
  - Process completed and failed events.
  - The ESB as an event source (`WebhooksEsbSource`), with own-event skipping and CloudEvent-id dedup.
  - Custom events (`Webhooks.fire`) and a channel API for other qbits (`Webhooks.deliver`).
- **Delivery engine:**
  - An event id and idempotency key on every delivery.
  - Atomic claims safe across replicas (a unique attempt row) with leases.
  - Dead letters with Replay, and serial delivery per endpoint.
  - Rate limits per endpoint, 429 `Retry-After` handling without blocking the runner, and auto-disable after failed probations.
  - Retention purge.
- **Subscriptions:**
  - Record filters (QQQ query filter JSON), record security matching and a read-permission check on subscribe.
  - Detail levels, include and exclude field lists.
- **Alerts:** raised through the Alerts producer SPI when present.
- **App:**
  - A home dashboard (delivery volume, failures, dead letters, attention list, latency).
  - Plain-language table and record actions with the standard review and result screens.
- **Integrations:** ESB, Quick Search and API hooks (`WebhooksIntegrations`).
- **Repository:** Postgres DDL in docs/ddl; JaCoCo gate; Checkstyle in `verify`; Maven wrapper; repo-standard files.

### Changed
- Tables renamed to `webhooks_endpoint`, `webhooks_endpoint_secret`, `webhooks_subscription`, `webhooks_delivery`, `webhooks_delivery_attempt`; permissions to `webhooks.view / manage / admin`.
- Payload envelope is now `{id, type, timestamp, source, sourceEventId, data}`.
- One scheduled delivery process replaces the per-webhook jobs.
- `httpTimeoutMillis` is now honoured.
- Builds against QQQ 4.1.0-RC.4 by default.

### Removed
- `webhookEventContent` (the payload is a column of `webhooks_delivery`).

## [0.3.0] - 2025-12-28
- Last 0.x release (Java 21, qbit-build-parent).
