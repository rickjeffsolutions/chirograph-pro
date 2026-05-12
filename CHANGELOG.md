# Changelog

All notable changes to ChirographPro are noted here. I try to keep this updated but no promises.

## [2.4.1] - 2026-04-29

- Hotfix for the county recorder lookup table that was returning stale FIPS codes for three parishes in Louisiana — somehow this only broke in production (#1337)
- Fixed deed signature block rendering when the grantor name contains a suffix (Jr., III, etc.) that was getting swallowed by the seal overlay
- Minor fixes

## [2.3.0] - 2026-02-14

- Added support for Polygon and Arbitrum settlement event ingestion alongside the existing Ethereum mainnet listener; the ABI parsing was already mostly there, just needed the chain ID routing wired up properly (#892)
- Jurisdiction template engine now handles community property states differently from title-theory vs. lien-theory states — this was a long time coming and fixes a whole category of malformed warranty deed output
- Improved the recorder status tracker so it actually distinguishes between "submitted," "pending review," and "stamped/recorded" instead of lumping the last two together (#441)
- Performance improvements

## [2.1.2] - 2025-11-03

- Patched an edge case where simultaneous multi-parcel smart contract settlements would generate deed instruments with duplicate grantor-grantee indexing, which at least two county systems apparently reject on ingest (#788)
- The archaic habendum clause library got a significant cleanup — some of the older boilerplate was pulling from the wrong century's statute language for certain Midwestern jurisdictions, which nobody noticed because it still sounded plausible
- Minor fixes

## [2.0.0] - 2025-09-08

- Major overhaul of the document rendering pipeline; moved away from the old template string concatenation approach to a proper deed-section graph that respects inter-clause dependencies before final serialization
- Smart contract event listener is now configurable per deployment instead of hardcoded — you can finally point it at a testnet without recompiling (#204)
- Broke the monolithic `DeedGenerator` class into something more maintainable; the old one was doing way too much and I kept getting confused by my own code
- Added preliminary support for electronic notarization acknowledgment blocks (RON) though most recorders still won't touch these, so treat it as beta