# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Fixed

- Allow apps to import the adapter without installing `@creit.tech/stellar-wallets-kit` at runtime

## [0.3.0]

### Fixed

- Clear the active scope alongside the address when the session no longer exposes a Stellar account, so `getNetwork()` no longer answers while the adapter is disconnected
- Account switching ([#16](https://github.com/MetaMask/connect-stellar/pull/16))

## [0.2.0]

### Added

- Connect stellar v2 ([#8](https://github.com/MetaMask/connect-stellar/pull/8))

### Fixed

- Fix Stellar signing method requests ([#7](https://github.com/MetaMask/connect-stellar/pull/7))

## [0.1.0]

### Added

- SEP-0043 compliant adapter (`MetaMaskStellarAdapter`) for signing transactions, Soroban auth entries, and messages via MetaMask ([#2](https://github.com/MetaMask/connect-stellar/pull/2))
- Stellar Wallets Kit integration (`MetaMaskModule`) ([#2](https://github.com/MetaMask/connect-stellar/pull/2))
- Session management with auto-restore on page reload ([#2](https://github.com/MetaMask/connect-stellar/pull/2))
- `sessionChanged` event handling for real-time sync with MetaMask ([#2](https://github.com/MetaMask/connect-stellar/pull/2))
- Exported SEP-0043 primitives (`Scope`, `NETWORK_PASSPHRASE`, `NETWORK_NAME`) for direct multichain API usage ([#2](https://github.com/MetaMask/connect-stellar/pull/2))

[Unreleased]: https://github.com/MetaMask/connect-stellar/compare/v0.3.0...HEAD
[0.3.0]: https://github.com/MetaMask/connect-stellar/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/MetaMask/connect-stellar/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/MetaMask/connect-stellar/releases/tag/v0.1.0
