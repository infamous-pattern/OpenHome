# Changelog

## 2.0.6 — 2026-12-21

- Update rustls-webpki, Quinn, url, and serde_json to versions with security fixes.
- Update Tokio to 1.54.2, anyhow to 1.0.105, and log to 0.4.35.
- Omit Homebridge service IDs and characteristic UUIDs from Switch and Adjust State diagnostics.
- Verify both Linux binaries, the universal plugin, and release checksums before publishing.

## 2.0.5 — 2026-10-20

- Update tokio from 1.53.2 to 1.53.3.
- Update serde_json from 1.0.151 to 1.0.154.
- Preserve existing action identifiers and saved-settings format.

## 2.0.4 — 2026-10-14

- Update rustls to 0.23.46 and quinn-proto to 0.11.18 to address security advisories.
- Update log to 0.4.34, tokio to 1.53.2, and openaction to 2.8.0.
- Preserve existing action identifiers and saved-settings format.

## 2.0.3 — 2026-09-21

- Updated rustls from 0.23.42 to 0.23.45 to fix RUSTSEC-2026-0285.
- Updated rustls-webpki from 0.103.13 to 0.103.15 to satisfy the patched rustls dependency.
- Rebuilt Linux plugin packages with the patched dependencies.

## 2.0.2 — 2026-08-12

- Added automatic startup connection recovery after Fedora login.
- Added a 3-second network-readiness grace period before the first Homebridge probe.
- Added bounded reconnect backoff: 2, 5, 10, 30, then 60 seconds.
- Added a 60-second live Homebridge health check that does not treat stale catalogue data as online.
- Refreshes visible Devices, Switch, Adjust State, and Brightness actions immediately after reconnect.
- Reconnects automatically after system wake and after connection-related action failures.
- Preserves last-known state during background outages and suppresses repeated identical connection errors.

## 2.0.1 — 2026-07-28

- Renamed the project and plugin to OpenHomeB.
- Changed the plugin ID and action namespace to `com.infamous-pattern.openhomeb`.
- Renamed the Rust binary, property-inspector assets, build outputs, release files, workflows, documentation, and screenshots to use OpenHomeB/openhomeb.
- Removed personal-name references from project metadata and source files.
- Fixed GitHub release validation failures caused by unused imports and Clippy warnings promoted to errors.
- Updated GitHub Actions checkout steps to `actions/checkout@v5`.
- Split release validation into discrete formatting, test, Clippy, JavaScript, and Python steps.
- Preserved the complete 2.0 feature set and Homebridge behaviour.

## 2.0.0 — 2026-07-27

- Added a dedicated Brightness action supporting OpenDeck keys and encoders.
- Added increase, decrease, fixed-value, and preset-cycle key/encoder-press modes.
- Added relative encoder rotation with Homebridge min/max/min-step enforcement.
- Added optional automatic power-on when increasing brightness.
- Added post-write brightness confirmation and live polling.
- Added configurable Switch and Brightness label modes and optional success feedback.
- Added proactive token renewal before reported expiry while retaining one retry after HTTP 401.
- Added authentication and token timing diagnostics in the property inspector.
- Added a shared, configurable device-catalogue cache across all action instances.
- Added manual cache-bypassing refresh and stale-cache fallback.
- Added manufacturer, model, serial number, and firmware metadata.
- Added room and device-category filters.
- Added conservative parsing for current and selected legacy Homebridge accessory response structures.
- Updated the mock server and automated tests for brightness writes and the complete 2.0 feature contract.

## 0.1.4 — 2026-07-27

- Fixed Homebridge characteristic mapping from the serialized `type` field.
- Automatically selected the sole compatible Boolean characteristic for Switch actions.
- Accepted UUID-only legacy selections and resolved the canonical type before writes.

## 0.1.3 — 2026-07-27

- Moved Switch toggling to `keyDown`.
- Added detailed write and confirmation logging.
- Added service-ID URL encoding and a property-inspector Switch test command.

## 0.1.2 — 2026-07-27

- Stopped saving connection fields while typing.
- Added URL validation, UUID-first selection, stale-selection reconciliation, polling safeguards, and deduplicated errors.

## 0.1.1 — 2026-07-27

- Added strict Boolean Switch filtering, current-state display, post-write refresh, and automatic reauthentication after HTTP 401.

## 0.1.0 — 2026-07-27

- Initial Linux-native OpenDeck release with discovery, Switch, Set State, Adjust State, UI launch, authentication, polling, and Fedora packaging.
