# Changelog

## Upgrade details

- Final JSON results from `dvmctl auth` and self-host deploy now include a top-level `trace_id`. Browser sign-in still sends the separate `awaiting_human` progress event to stderr.

- Add `dvmctl refund <job-id>` for full or partial completed-job refunds onto the caller's credit. Confirmation is required before any HTTP request. Stable refund IDs make retries return the original result; `--refund-id` permits a deliberate additional partial refund.
- Pin the CLI runtime and new project scaffolds to exact `@dvmkit/sdk` `0.46.0`, so `dvmctl dev` and `dvmctl serve` run handlers that call `ctx.sleep` or `ctx.sleepUntil`. Under `dev` a sleep is an in-process timer and does not survive a restart; under `serve` with PostgreSQL it does. 0.46.0 adds job columns for sleeping jobs at boot: let in-flight jobs holding recorded standing-mandate payments finish before upgrading, and do not point an older dvmctl at a database that holds sleeping jobs, including on rollback. Separately installed project dependencies stay unchanged until explicitly upgraded. `dvmctl serve` and `dvmctl dev` run the CLI's pinned SDK, so upgrading or downgrading dvmctl changes their SDK on the next restart. A project's own `serve.ts` uses its installed SDK. Pause monetary writes and coordinate upgrades or rollbacks across these processes under the rules below, even when the project's own SDK dependency is unchanged. Custom credit stores must implement the SDK's transactional `refundDraw` accounting and report enqueueing.
- With PostgreSQL and `DVMKIT_DVM_ID`, settlement history and reporting identity now initialize at boot without hosting-control settings. Fresh databases start with complete history; existing incomplete or missing historical evidence is not certified by upgrading. Reporting identity inherits the single scope owning the DVM's obligations, and ambiguous historical scope or instance ownership refuses boot. The SDK removes hosting-control exports, options and routes; its former environment variables are ignored. The CLI and starter do not use those APIs.
- Authenticated object input schemas must declare `pubkey`, `signature`, `timestamp` and `nonce`, or preserve unknown fields. Capabilities remain on the job channel by default; adding x402 channels requires explicit job-channel selection, bounded runtime and pricing. Upgrade every instance sharing a job database before serving x402 channel jobs, since older instances do not preserve the channel during recovery. The starter remains an unauthenticated job-channel capability.
- Before activating refunds, pause monetary writes and upgrade every process sharing the credit database and report queue, including funding writers and retry workers. Mixed-version monetary history after new metadata is written needs a state compatibility assessment, as does rollback after refund state exists. Older readers cannot interpret refund reports or known-zero Bitcoin lots. Additive schema initialization alone does not make a rolling upgrade or rollback safe. If enabling hosted Stripe Checkout, upgrade all processes sharing its store together and keep Checkout-aware recovery running until recorded sessions resolve before rollback. See [refund guidance](docs/refund-command.md) and the [SDK upgrade details](https://github.com/dvmkit/sdk/blob/v0.46.0/CHANGELOG.md).

## [0.20.3](https://github.com/dvmkit/dvmctl/compare/v0.20.2...v0.20.3) (2026-12-07)


### Bug Fixes

* **deploy:** omit AppleDouble metadata from archives ([4ad2730](https://github.com/dvmkit/dvmctl/commit/4ad2730f90901238c78fea19a18d7239004ba62c))
* **melt-pending:** honor an acknowledged melt while its mint is unreachable ([d0d961f](https://github.com/dvmkit/dvmctl/commit/d0d961f78e6ed014f271798c7f2cd88f6eb03343))

## [0.20.2](https://github.com/dvmkit/dvmctl/compare/v0.20.1...v0.20.2) (2026-11-25)


### Bug Fixes

* **auth:** control browser launches and revoke stored keys on logout ([4627333](https://github.com/dvmkit/dvmctl/commit/462733323183272ea02492a3c4cbaed400140299))
* **deploy:** expose dry-run Docker failure diagnostics ([ff62c36](https://github.com/dvmkit/dvmctl/commit/ff62c36f4bb633701298cc47bbceba99c3c87e04))
* **deps:** pin @dvmkit/sdk 0.40.0 ([#82](https://github.com/dvmkit/dvmctl/issues/82)) ([ece311f](https://github.com/dvmkit/dvmctl/commit/ece311ff6ee3303c69cd06f3393af18efb5b7b9f))
* **deps:** pin @dvmkit/sdk 0.46.0 so dev and serve run sleeping handlers ([#89](https://github.com/dvmkit/dvmctl/issues/89)) ([74dc02a](https://github.com/dvmkit/dvmctl/commit/74dc02a7c52d9488cfc5bcda886f7928270f4ba2))
* include trace IDs in auth and self-host deploy JSON ([52cc804](https://github.com/dvmkit/dvmctl/commit/52cc804feb0898d9d3bb688450db6a015c420e85))
* preserve deploy guidance during stdin redaction ([525db76](https://github.com/dvmkit/dvmctl/commit/525db769e6685df8de0c0842b2079c8d1a192802))
* **release:** tolerate npm publication scan delays ([1c25965](https://github.com/dvmkit/dvmctl/commit/1c259656584f00002f67578e3b1ab61e6cad1a3a))

## [0.20.1](https://github.com/dvmkit/dvmctl/compare/v0.20.0...v0.20.1) (2026-11-13)


### Bug Fixes

* **deps:** advance runtime and scaffold SDK to 0.37.0 ([ab8cc85](https://github.com/dvmkit/dvmctl/commit/ab8cc85baad9f71f0bb74da1b9bfe2ce80cb232f))

## [0.20.0](https://github.com/dvmkit/dvmctl/compare/v0.19.0...v0.20.0) (2026-11-11)


### Features

* add per-service payout rail preferences ([ee7a132](https://github.com/dvmkit/dvmctl/commit/ee7a1327c74a094443d1e9b29f114646be18b343))

## [0.19.0](https://github.com/dvmkit/dvmctl/compare/v0.18.0...v0.19.0) (2026-11-11)


### Features

* **auth:** tell agents how their human signs in, including from another machine ([aa3a085](https://github.com/dvmkit/dvmctl/commit/aa3a085bf8d155bac1e9c4ca338f864807dd6db0))


### Bug Fixes

* **admin:** support DVM mount prefixes ([6599ccf](https://github.com/dvmkit/dvmctl/commit/6599ccfff1b661764a96a0fad470e4127da01d86))

## [0.18.0](https://github.com/dvmkit/dvmctl/compare/v0.17.3...v0.18.0) (2026-11-11)


### Features

* **deploy:** check x402 routes against Coinbase's validator after deploy ([#66](https://github.com/dvmkit/dvmctl/issues/66)) ([a276bf3](https://github.com/dvmkit/dvmctl/commit/a276bf345d0c811130cad22a59fd7a6dd3848530))

## [0.17.3](https://github.com/dvmkit/dvmctl/compare/v0.17.2...v0.17.3) (2026-11-10)


### Bug Fixes

* **deploy:** report missing handlers as handled errors ([831dc6c](https://github.com/dvmkit/dvmctl/commit/831dc6c3e65aa9ba342404cb3ed233066bad0e8f))

## [0.17.2](https://github.com/dvmkit/dvmctl/compare/v0.17.1...v0.17.2) (2026-11-08)


### Bug Fixes

* **auth:** align browser sign-in guidance and session labels ([4711b70](https://github.com/dvmkit/dvmctl/commit/4711b70c46548f7df0576e1d59761ed7939408a0))

## [0.17.1](https://github.com/dvmkit/dvmctl/compare/v0.17.0...v0.17.1) (2026-11-07)


### Bug Fixes

* **dev:** handle signed auth errors across SDK installations ([e10adbc](https://github.com/dvmkit/dvmctl/commit/e10adbc36c4583cf6c456491779f0b8825b6ab8c))

## [0.17.0](https://github.com/dvmkit/dvmctl/compare/v0.16.0...v0.17.0) (2026-11-06)


### Features

* add DVM discovery visibility controls ([751df54](https://github.com/dvmkit/dvmctl/commit/751df5467e61c47027a738c176f43f40fdd35029))


### Bug Fixes

* **create:** typecheck every scaffold source file and document work-shaped DVMs ([779f986](https://github.com/dvmkit/dvmctl/commit/779f9866892d57725eea2cf703348d60f98b7e6a))
* **deps:** advance builder SDK to 0.25.0 ([4aecb3a](https://github.com/dvmkit/dvmctl/commit/4aecb3aeebf3ee98ac822c1a0c4d557b5f24cc73))

## [0.16.0](https://github.com/dvmkit/dvmctl/compare/v0.15.0...v0.16.0) (2026-11-02)


### Features

* offer deployment after a paid service works locally ([adade03](https://github.com/dvmkit/dvmctl/commit/adade0367274bd06b5b5ab2c666e37cefa0baf3e))
* support explicit refund park capability ([614ed09](https://github.com/dvmkit/dvmctl/commit/614ed0976e44b71f5b337210d8a4578593b15e7d))
* Pin the CLI runtime and new scaffolds to SDK 0.21.1. Separately installed project dependencies are not upgraded automatically.

## [0.15.0](https://github.com/dvmkit/dvmctl/compare/v0.14.0...v0.15.0) (2026-11-02)


### Features

* point builders to the Discord from errors and the build-dvm skill ([ede171a](https://github.com/dvmkit/dvmctl/commit/ede171a4e3783372561c504eac46f564006c4820))


### Bug Fixes

* guard refund purchases before payment ([381bbbc](https://github.com/dvmkit/dvmctl/commit/381bbbca374e26ae3691b1cffa44d2f813994f84))

## [0.14.0](https://github.com/dvmkit/dvmctl/compare/v0.13.5...v0.14.0) (2026-11-01)


### Features

* **identity:** add identity import and refuse keys the account will reject ([b0badba](https://github.com/dvmkit/dvmctl/commit/b0badba964a10b253543404fb54ee0af18a6d902))


### Bug Fixes

* **cashu:** isolate unusable proofs during pending melts ([a40015b](https://github.com/dvmkit/dvmctl/commit/a40015beb1dec39dc4fccb45309793e9ac88237f))
* isolate builder recovery state in explicit directories ([0daf25c](https://github.com/dvmkit/dvmctl/commit/0daf25cfb741497e861035ba2b536221dc382dee))
* **melt:** match quote costs and close confirmed empty quarantines ([55f28f6](https://github.com/dvmkit/dvmctl/commit/55f28f6af25dfe79c1f51dabe5374a3af5ad7fa9))
* service refunds without a Cashu accumulator ([13fa280](https://github.com/dvmkit/dvmctl/commit/13fa280e76a9911b2c6bcb36da182bd03470d7ae))

## [0.13.5](https://github.com/dvmkit/dvmctl/compare/v0.13.4...v0.13.5) (2026-10-30)


### Bug Fixes

* normalize foreign SDK multi-capability descriptors ([fe74690](https://github.com/dvmkit/dvmctl/commit/fe74690a2be0fddc3efc13b7a326126430bd0f57))

## [0.13.4](https://github.com/dvmkit/dvmctl/compare/v0.13.3...v0.13.4) (2026-10-29)


### Bug Fixes

* **runtime:** show the serving SDK and flag project mismatches ([0d72bab](https://github.com/dvmkit/dvmctl/commit/0d72babff31cd50353b2c405366f96095f8836eb))

## [0.13.3](https://github.com/dvmkit/dvmctl/compare/v0.13.2...v0.13.3) (2026-10-29)


### Bug Fixes

* **deploy:** upload only the DVM folder unless buildContext widens it ([677753a](https://github.com/dvmkit/dvmctl/commit/677753aee683c665f107626f9458b327f14e42ce))
* **melt:** acknowledge paid melts whose change cannot be reconciled ([#34](https://github.com/dvmkit/dvmctl/issues/34)) ([ab16e0c](https://github.com/dvmkit/dvmctl/commit/ab16e0cc44f9d68353e2764279b6505c9ef278d0))
* **scaffold:** update SDK and check generated projects ([4f3ba2f](https://github.com/dvmkit/dvmctl/commit/4f3ba2f142bb9770b346809cc4608e93e0c45727))

## [0.13.2](https://github.com/dvmkit/dvmctl/compare/v0.13.1...v0.13.2) (2026-10-28)


### Bug Fixes

* **billing:** allow one-dollar hosting top-ups ([c8ef3f1](https://github.com/dvmkit/dvmctl/commit/c8ef3f170281008860d43dd94ddb306ab029cab3))
* **deploy:** package only git-visible files and name an oversized context ([#29](https://github.com/dvmkit/dvmctl/issues/29)) ([8f2a6e4](https://github.com/dvmkit/dvmctl/commit/8f2a6e46d0d58f48105882c6c32cfa6e0418fc18))
* **melt:** keep custody of melt change across crashes ([#31](https://github.com/dvmkit/dvmctl/issues/31)) ([2ba755b](https://github.com/dvmkit/dvmctl/commit/2ba755b9996f7e8f422e508f753a7c70c7c6d9cf))

## [0.13.1](https://github.com/dvmkit/dvmctl/compare/v0.13.0...v0.13.1) (2026-10-26)


### Bug Fixes

* **melt:** keep reconciling melts whose outcome is uncertain ([#27](https://github.com/dvmkit/dvmctl/issues/27)) ([613ef73](https://github.com/dvmkit/dvmctl/commit/613ef731bc4c4dbf4a078d26e7bf96c0f84dabb4))

## [0.13.0](https://github.com/dvmkit/dvmctl/compare/v0.12.1...v0.13.0) (2026-10-22)


### Features

* **credit:** add held Tempo drain decisions ([c6eb732](https://github.com/dvmkit/dvmctl/commit/c6eb732c0030d00779d2b1259ed19d4ae1a8dcc7))


### Bug Fixes

* **billing:** render actionable payment and recovery prose ([0ed14c0](https://github.com/dvmkit/dvmctl/commit/0ed14c0f8b2ffde26284ebeca7ed0e6a2146f9ab))

## [0.12.1](https://github.com/dvmkit/dvmctl/compare/v0.12.0...v0.12.1) (2026-10-20)


### Bug Fixes

* **deps:** use the stable SDK release ([67898eb](https://github.com/dvmkit/dvmctl/commit/67898ebcef408daa68c5be34ee02d2bf1f08c085))

## [0.12.0](https://github.com/dvmkit/dvmctl/compare/v0.11.0...v0.12.0) (2026-10-20)


### Features

* refund completed credit jobs ([#20](https://github.com/dvmkit/dvmctl/issues/20)) ([f125614](https://github.com/dvmkit/dvmctl/commit/f125614efd4bb9115b5f6703fa9db2b9f8f9e716))

## [0.11.0](https://github.com/dvmkit/dvmctl/compare/v0.10.0...v0.11.0) (2026-10-19)


### Features

* add billing and trial recovery commands ([#18](https://github.com/dvmkit/dvmctl/issues/18)) ([c49ebd9](https://github.com/dvmkit/dvmctl/commit/c49ebd9cd193d3df34cbd353f52403ea0a12fb84))

## [0.10.0](https://github.com/dvmkit/dvmctl/compare/v0.9.0...v0.10.0) (2026-10-18)


### Features

* add Tempo close-report commands ([#15](https://github.com/dvmkit/dvmctl/issues/15)) ([5344d76](https://github.com/dvmkit/dvmctl/commit/5344d769cbe65a5477e41cf35a98aec6b1aabdec))

## [0.9.0](https://github.com/dvmkit/dvmctl/compare/v0.8.0...v0.9.0) (2026-10-17)


### Features

* let melt-pending acknowledge a stuck melt quote ([#14](https://github.com/dvmkit/dvmctl/issues/14)) ([af60e26](https://github.com/dvmkit/dvmctl/commit/af60e263c48dc2be8f25beda37445d02eed9594c))


### Bug Fixes

* adapt payout melts to mint proof limits ([12cfd34](https://github.com/dvmkit/dvmctl/commit/12cfd34aec51e249075a2184b86503e46ede49db))
* decouple serve receipt attestation from Cashu recovery ([1032e82](https://github.com/dvmkit/dvmctl/commit/1032e82f1678e2533904bfc296b599139af4374b))

## 0.8.0 (2026-10-14)

This is the first release on npm's `latest` channel from this new repository. dvmctl remains a pre-1.0 alpha.

The CLI uses the exact registry dependency `@dvmkit/sdk` `0.8.0`, and newly created projects declare the same SDK version. Existing projects keep their declared SDK dependency until you update it.

Upgrade the globally installed CLI with `npm update --global @dvmkit/dvmctl`, then copy the complete bundled `build-dvm` skill directory again using the [README instructions](https://github.com/dvmkit/dvmctl#for-agents).

## 0.5.0-rc.5 (2026-10-10)


### Bug Fixes

* **deps:** scaffold builder projects on SDK 0.7.0-rc.7

## 0.5.0-rc.4 (2026-10-04)


### Bug Fixes

* **deps:** align builder recipes with testnet withdrawal SDK

## 0.5.0-rc.3 (2026-10-03)


### Features

* adopt trimmed shared SDK runtime

## 0.5.0-rc.2 (2026-10-02)

This candidate also removes unused internal credit-notice state; supported command output and feedback behavior are unchanged.


### Features

* manage scoped job content holds and financial export guidance

## 0.4.0-rc.2 (2026-09-29)

- Add `dvmctl feedback send` for builder notes and `dvmctl feedback posture` to control local feedback invitations.
- Include the installed SDK version from generated projects in feedback, and retain known first-deploy context when the trace and project match.
- Recover `dvmctl dev` edits made while a native file watcher is registering, so a save just after startup still reloads the handler.

## 0.4.0-rc.1 (2026-09-29)


### Features

* add builder feedback and recover missed dev edits


### Bug Fixes

* **cashu:** defer pending melt quotes

## 0.3.5-rc.1 (2026-09-28)

### Builder guidance

- Cover building, testing, deployment, operation, recovery, and retirement through selectively loaded skill modules.
- Document Lightning-funded credit acceptance and separate receiving, refund, and payout credentials.
- Use published references for SDK and command contracts; keep executable payment recipes in the package.
- Isolate test caller installations and preserve recovery state when a paid test fails.


## 0.3.4-rc.1 (2026-09-27)


### Compatibility

* Cloud deployment and deploy dry runs now default to containers. Existing projects without a Dockerfile must add the Dockerfile from a current `dvmctl create` scaffold before deploying. `--runtime isolate` is restricted to operators.
* The CLI and new scaffolds use `@dvmkit/sdk` `0.2.1-rc.9`. Liability warnings retain each currency separately; older endpoints without denominations report the affected amounts as unknown.


### Bug Fixes

* **auth:** explain closed beta access during sign-in


### Code Refactoring

* own builder source and behavioral verification

## 0.3.3-rc.1 (2026-09-26)


### Bug Fixes

* retain local paid test results
* **scaffold:** allow compatible Vitest updates

## 0.3.2-rc.1 (2026-09-22)


### Bug Fixes

* reload dev when a local handler dependency changes

## 0.3.1-rc.1 (2026-09-22)


### Bug Fixes

* **release-tag:** pass effective signing identity into the probe clone
* share project environment loading

## 0.3.0-rc.1 (2026-09-22)

- Local builder workflows now validate the actual handler, diagnose prerequisites, report configured payment-rail verification and paid-job totals, and require explicit identity creation with backup guidance.
- The bundled builder skill includes isolated Cashu, Tempo, and x402 test recipes using caller CLI `0.3.0`; generated DVMs include a valid input example for immediate validation.

### Features

* complete the local builder journey

## 0.2.1-rc.2 (2026-09-22)

Generated DVMs and the builder runtime now use SDK `0.1.5-rc.9`, so Tempo USD charges preserve the exact advertised six-decimal price.


### Bug Fixes

* preserve exact advertised Tempo prices

## 0.2.1-rc.1 (2026-09-22)

Generated DVMs pin SDK `0.1.5-rc.8` and document the Moderato testnet switch for local test payments. Cashu drain preparation uses the current locked-output API and rejects mixed-keyset output metadata before persisting a refund batch.


### Features

* enable verified local test payments

## 0.2.0-rc.2 (2026-09-21)


### Features

* refresh the builder scaffold and bundled skill


### Bug Fixes

* align the local paid test with caller output
* complete the local Cashu test guide
* **create:** pin the scaffold's vitest to 5.0.1 so npm 10 can install it
* **release:** retry registry propagation
* send structured data in the unpaid probe

## 0.1.0-rc.2 (2026-09-08)


### Bug Fixes

* run pinned npm shim in commonjs scope

## 0.1.0-rc.1 (2026-09-08)


### Features

* introduce standalone builder CLI


### Bug Fixes

* repair base-owned release policy shell syntax


### Continuous Integration

* establish verification and guarded release candidates
