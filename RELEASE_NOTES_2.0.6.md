# OpenHomeB 2.0.6

OpenHomeB 2.0.6 is a security and maintenance release for the Linux OpenDeck plugin.

## What changed

- Updated rustls-webpki to 0.103.16, quinn-proto to 0.11.19, quinn-udp to 0.5.16, url to 2.5.9, and serde_json to 1.0.157. These updates address security advisories in the dependency tree.
- Updated Tokio to 1.54.2 for runtime fixes, anyhow to 1.0.105, and log to 0.4.35.
- Removed Homebridge service IDs and characteristic UUIDs from Switch and Adjust State diagnostics.

## Installation

Download `openhomeb-2.0.6-linux-universal.streamDeckPlugin` and install it through OpenDeck's **Plugins** screen. Restart OpenDeck after replacing the older build. The action IDs and saved-settings format are unchanged, so existing assignments carry over from 2.0.5.

The release includes standalone x86_64 and aarch64 Linux binaries, the universal plugin package, and `SHA256SUMS`.

## Validation

The release workflow runs Rust, JavaScript, and Python checks, builds both Linux targets, and verifies that the universal package contains the matching executables before publication. Release validation covers the builds and package. Live OpenDeck and Homebridge interaction was outside the scope of this release's testing.
