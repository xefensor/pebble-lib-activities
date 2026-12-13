# Pebble Activities

An embedded library and provider convention for semantic ongoing activities on stock PebbleOS.

## Download

[Version 0.4.6](https://github.com/xefensor/pebble-lib-activities/releases/tag/v0.4.6) is the current standalone prerelease.

[Package](https://github.com/xefensor/pebble-lib-activities/releases/download/v0.4.6/pebble-activities-0.4.6.tgz) (includes the SDK archive) · [checksums](https://github.com/xefensor/pebble-lib-activities/releases/download/v0.4.6/SHA256SUMS.txt).

**Pebble Store apps pin an exact archive.** For example, [`pebble-activities-0.4.6-dev.4.tgz`](https://github.com/xefensor/pebble-app-timer/blob/main/vendor/pebble-activities-0.4.6-dev.4.tgz) is the archived package used by the current Store builds that bundle this library. SHA-256: `f7bc58a05fa34f46b011e6630472db723644ff9182b47a8aecd4c143b6923dd2`. Do not substitute the standalone release when reproducing a Store build.

Package name: `pebble-activities`. This library is bundled by a host app; it is not installed on
the watch separately.

Download the package into your project’s `vendor/` directory, then pin it locally:

```sh
npm install --save-exact ./vendor/pebble-activities-0.4.6.tgz
```

Commit the lockfile and upstream checksum/provenance record. Consumer upgrades are independent.

```js
var summary = require('pebble-activities/summary');
```

Use schema 4 summaries for new providers and the explicit ACT3 native profile. [Provider and
host usage](docs/USAGE.md) · [Summary specification](docs/SUMMARY-SPECIFICATION.md). Providers
own source truth; consumers own placement and presentation. Schema 1–4 and ACT1–3 remain
compatible.

## Compatibility

The development SDK targets are **Emery / Time 2, Flint / Pebble 2 Duo and Gabbro / Round 2**, using **Pebble SDK 4.44**.

## Version 0.4.6

- Applies provider opt-out and activity ordering immediately without waiting for source discovery.
- Notifies hosts when supporting activity data expires without sending a redundant watch packet.
- Preserves ACT1–3, schema 1–4, saved identities and owner authority. Built for Emery and Gabbro using Pebble SDK 4.44.

## Version 0.4.4

- Retry failed source bindings during configuration and periodic discovery while

## Development

Use Node 22, Python 3.12 and a C compiler. SDK builds additionally need Pebble SDK 4.44 on
PATH.

```sh
npm ci --ignore-scripts
npm test
npm run build
npm run pack:candidate
```

[Contributor guide](CONTRIBUTING.md) · [Release preparation](docs/RELEASING.md) · [History index](docs/history/index.md).
Development outputs belong in ignored `build/`; published archives stay frozen.

## Licence

[PolyForm Noncommercial 1.0.0](LICENSE). Preserve bundled third-party notices and attribution.

## Version 0.4.5

Builds the unchanged ACT1–3 / schema 1–4 runtime for Emery and Gabbro with SDK 4.44. Public APIs, leases, identities and owner authority are unchanged.

This is local release preparation; published downloads above remain frozen.
