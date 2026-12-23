# VisiCore - The Mac Pack Extension (GPU)

[![Latest release][badge-latest]][latest] [![License][badge-license]][license]

## About this Pack

This extension adds GPU, power, temperature, and memory readings from Apple
silicon Macs to [VisiCore - The Mac Pack][core]. You can also use it alone, or
with the [Power extension][power]. It suits Macs that run GPU work, such as
local AI models. Each Source is off by default.

## Deployment

For the macmon Source, first install [macmon][macmon] on each Mac, for example
with `brew install macmon`.

1. In your Fleet, open **More > Packs**. On a single Edge Node, open
   **Processing > Packs**.
2. Select **Add Pack > Import from URL** and paste this address:

   ```text
   https://github.com/VisiCore/vct-visicore-edge-the-mac-pack-gpu-io/releases/latest/download/vct-visicore-edge-the-mac-pack-gpu-io.crbl
   ```

3. Open the Pack's **Sources** and turn on the ones you need.
4. Commit and deploy, then check each Source's **Live Data**.

The Pack includes Sources but no Destination. Its events go to your Fleet's own
Routes, so one of those must send them to your Destination. Don't also select
the Pack as a Pipeline in a Fleet Route: its events would be processed twice.

### Macs that go offline

Cribl can lose the Pack's events while a Mac is offline. To keep them, turn on a
[persistent queue][queue] in your Destination:

- Set **Backpressure behavior** to **Persistent Queue**.
- In **Persistent Queue Settings**, set **Mode** to **Always On**.
- For a Cribl HTTP Destination, turn off **Load balancing**. In our tests with
  TLS and no network, the queue lost events while it was on.

Some events may arrive twice after a Mac reconnects.

## Sources

| Source | Command | Default interval |
| --- | --- | --- |
| `vct_in_macos_macmon` | `macmon pipe -s 1` | Every 60 seconds |
| `vct_in_macos_wired_memory` | `vm_stat && sysctl iogpu.wired_limit_mb` | Every 60 seconds |

By default, the macmon Source runs `/opt/homebrew/bin/macmon`. If yours is
elsewhere, change the path in the Source's command.

## Fields

macmon events are JSON with GPU use, power, temperatures, and memory. Wired
memory events get `wired_bytes`, `wired_ceiling_bytes` (the GPU limit), and
`wired_ratio`. There is no ratio when the Mac has no GPU limit set.

Every Source sets a `datatype`, and the Pack's Routes use it. To use your own
names, change the `vct_datatype_…` values under **Knowledge > Variables**. The
Routes follow.

All events also get standard [OCSF][ocsf] fields for the product and operating
system.

### If you use Splunk

Splunk stores events in an `index` and labels them with a `sourcetype`. The
Pack leaves both out by default. To add them, set `vct_enable_splunk_fields` to
`true`. The `sourcetype` is then the same as the `datatype`. The index is
`mac_perf` by default; change it with `vct_index_performance`.

## Upgrades

See [Upgrade an Existing Pack][upgrade] in the Cribl docs.

## Release Notes

### Version 1.0.0

Initial release.

- Two Sources: macmon and wired memory.
- Named wired memory fields, OCSF fields, and optional Splunk fields.
- Sample events for every Pipeline. Personal details are replaced with example
  values.

## Authors

- Jacob Evans - <jevans@visicoretech.com>
- VisiCore Tech - <CriblPacks@VisiCoreTech.com>

## Contributing to the Pack

Open an issue or a pull request in the [GitHub repository][repo], or email
<CriblPacks@VisiCoreTech.com>. VisiCore Tech supports this Pack on a
best-effort basis.

## License

This Pack uses the following license: [Apache 2.0][license].

[badge-latest]: https://img.shields.io/github/v/release/VisiCore/vct-visicore-edge-the-mac-pack-gpu-io
[latest]: https://github.com/VisiCore/vct-visicore-edge-the-mac-pack-gpu-io/releases/latest
[badge-license]: https://img.shields.io/github/license/VisiCore/vct-visicore-edge-the-mac-pack-gpu-io
[license]: https://github.com/VisiCore/vct-visicore-edge-the-mac-pack-gpu-io/blob/main/LICENSE
[core]: https://github.com/VisiCore/vct-visicore-edge-the-mac-pack-io
[macmon]: https://github.com/vladkens/macmon
[power]: https://github.com/VisiCore/vct-visicore-edge-the-mac-pack-power-io
[ocsf]: https://schema.ocsf.io/
[queue]: https://docs.cribl.io/edge/persistent-queues-destinations/
[repo]: https://github.com/VisiCore/vct-visicore-edge-the-mac-pack-gpu-io
[upgrade]: https://docs.cribl.io/edge/packs/#upgrading
