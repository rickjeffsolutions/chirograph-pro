# Changelog

All notable changes to ChirographPro will be documented in this file.

Format loosely follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).
Versioning is *supposed* to be semver. Nadia keeps reminding me. I know, Nadia.

---

## [2.4.1] - 2026-05-19

### Fixed

- **Deed generation**: Grantee name field was getting truncated at 64 chars when the full legal name
  exceeded buffer — affected mostly trust entities with long names. Bumped internal buffer to 512.
  Was NOT a rendering issue, was always a serialization issue. Spent 3 hours convinced it was CSS. <!-- GH #1184 -->
- **Chain listener**: Reconnect logic was silently eating `ECONNRESET` errors and not re-registering
  the event subscription. Listener would appear healthy in dashboard but was actually deaf. This
  explains the Polk County incident from May 9th. Lo siento, Kevin.
- **Recorder registry sync**: Race condition between initial fetch and websocket patch stream could
  leave registry in half-applied state. Added a proper mutex around the merge step. <!-- issue #1201, open since like March, finally -->
- Deed PDF footer was rendering county name in ALL CAPS even when `preserveCase` was set — turns out
  `formatCounty()` was ignoring the flag entirely. Classic.

### Changed

- Chain listener now logs reconnect attempts at WARN level instead of DEBUG. You're welcome, ops team.
- Recorder registry sync interval dropped from 90s → 45s by default. Was too slow for high-volume
  county endpoints. Configurable via `REGISTRY_SYNC_INTERVAL_MS` if 45s is too aggressive for you.

### Notes

- Still haven't fixed the Maricopa edge case (#1177). Need the full schema from their portal first.
  // TODO: ping Reuben about this, he had contact at the county office

---

## [2.4.0] - 2026-04-30

### Added

- Multi-county batch deed generation — finally. Requested since basically forever (see #934).
- `ChainListenerOptions.retryPolicy` — exponential backoff config, three strategies: `linear`,
  `exponential`, `none`. Default is `exponential` with ceiling 30s.
- Recorder registry now caches to local SQLite by default. Cuts startup time dramatically on
  slow networks. Disable with `REGISTRY_CACHE=false` if needed.
- Legal description parser now handles metes-and-bounds *and* lot-block formats in same document.
  Edge cases probably exist. C'est la vie.

### Fixed

- Chain listener would crash on malformed block header if `strict` mode was off. Should have been
  tolerant, not fatal. Fixed.
- Deed stamp duty calculation was wrong for Arkansas (missing graduated bracket above $500k).
  // вот это было неловко

### Removed

- Dropped support for the old `v1/registry` XML endpoint. It's been deprecated since 2024.
  If you're still using it somehow, `LEGACY_REGISTRY=true` buys you one more release cycle.

---

## [2.3.5] - 2026-03-18

### Fixed

- Recorder registry sync would fail completely if any single county endpoint returned a 503.
  Now skips and retries that county next cycle. <!-- #1089 -->
- Fixed broken notary block when `witnessCount` was 0 — was rendering an empty `<witnesses/>`
  tag that some county upload portals rejected. Replaced with conditional omission.
- `DeedGenerator.fromTemplate()` was not cloning the template object before mutating it. Every
  template-based deed was poisoning the source template. How did this survive this long.

---

## [2.3.4] - 2026-02-27

### Fixed

- Hotfix: chain subscription was doubling up on reconnect, causing duplicate event callbacks.
  Discovered 10 minutes before the Whitmore demo. Never again. <!-- #1051 -->

---

## [2.3.3] - 2026-02-11

### Changed

- Upgraded `pdfkit` dependency to 0.15.x — resolves the font embedding issue on Linux hosts.
- Minimum Node version bumped to 20.x. 18 EOL is coming, get ahead of it.

### Fixed

- Locale handling for deed dates — was always formatting as `en-US` regardless of config. Fixed.
  The German users noticed immediately. Danke, Thomas.

---

## [2.3.2] - 2026-01-22

### Fixed

- Registry sync token refresh was not propagating to open chain listener connections.
  Auth would silently expire mid-session. <!-- #998 -->
- Minor: deed generation was emitting a spurious `\r` in the legal description block on Windows.

---

## [2.3.0] - 2026-01-05

### Added

- Initial recorder registry sync feature. Works for most counties. Some are still fax-only
  (yes, in 2026) so we can't do much there.
- Chain listener service extracted from core into `@chirograph/chain-listener` package.
- Basic deed template system. Docs are sparse. Will improve. (TODO: improve docs)

### Notes

- 2.2.x branch is now in maintenance-only mode. No new features, security patches only.

---

## [2.2.8] - 2025-11-14

### Fixed

- Last 2.2.x release before feature freeze. Patched XSS in deed preview iframe. Severity: low,
  but still. Should not have gotten through review. <!-- #877 -->

---

*Older entries archived in CHANGELOG.archive.md — didn't want this file getting absurd*