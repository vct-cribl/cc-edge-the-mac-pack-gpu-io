# VisiCore - The Mac Pack Extension (GPU)

[![PR checks][badge-ci]][ci] [![Release][badge-release]][release-wf]
[![Latest release][badge-latest]][latest] [![License][badge-license]][license]

**Apple silicon GPU, power and memory telemetry for Cribl Edge.**

This extension adds two Sources to a Cribl Edge Node on macOS. They run plain
commands that read GPU, power, temperature and wired memory values, and both
ship turned off. It works beside [VisiCore - The Mac Pack][core].

Exec Sources run commands, so this extension ships on GitHub only.

## Who should use it

Use it when you run GPU work on Apple silicon Macs, such as local AI models,
and want to watch GPU load, power draw, temperatures and wired memory.

## Before you install

- Run Cribl Edge on an Apple silicon Mac. The minimum version is
  `minLogStreamVersion` in [package.json](package.json).
- Install [macmon][macmon] for the macmon Source, for example with
  `brew install macmon`.
- Decide where the events go. The Pack has Sources and Routes, but no
  Destination. Its Routes send events on to your Fleet's own Routes, or to
  the global Routes on a single Edge Node. Events that match none of your
  Routes go to your default Destination.

## Install

1. On a single Edge Node, open **Processing > Packs**. In a Fleet, open
   **More > Packs**.
2. Select **Add Pack**, then **Import from File**. Upload the `.crbl` file
   from the [latest release][latest].
3. Commit and deploy.

Do not add this Pack as a Pipeline in the global Routes table. Its Sources
already send events through the Pack's own Routes.

## How to use

1. Open the Pack's **Sources** and turn on the ones you need.
2. Commit and deploy.
3. Open **Live Data** for each Source and check that events arrive.

| Source | Command | Every |
| --- | --- | --- |
| `vct_in_macos_macmon` | `macmon pipe -s 1` | 60 s |
| `vct_in_macos_wired_memory` | `vm_stat && sysctl iogpu.wired_limit_mb` | 60 s |

The macmon Source expects Homebrew's `/opt/homebrew/bin/macmon`. If macmon
is elsewhere on your Mac, change the path in the Source's command.

## What you get

| Pipeline | Each event holds |
| --- | --- |
| `vct_macos_macmon` | macmon's JSON: GPU use, power per rail, temperatures and RAM |
| `vct_macos_wired_memory` | The command's text, plus `wired_bytes`, `wired_ceiling_bytes` (the GPU limit) and `wired_ratio` |

There is no `wired_ratio` when the Mac has no GPU wired memory limit set.

## Routes and fields

Each Route and Pipeline is named `vct_` plus the `datatype` it handles. Every
Pipeline sets these fields:

- `sourcetype`: kept if the Source sets it, otherwise copied from `datatype`.
- `index`: the `vct_index_performance` Pack variable, `mac_perf` by default.
  In Splunk, use an events index.
- `metadata.version`: the OCSF version.
- `metadata.product`: `macOS` by `Apple`.
- `device.os`: `macOS`, with OCSF type ID 300.

Existing values are never overwritten, except `index`.

## Permissions

The commands read system counters and need no extra macOS permissions.

## Known limitations

- Apple silicon only. macmon does not run on Intel Macs.
- The macmon Source needs macmon installed.

## Release versions

| Version | Changes |
| --- | --- |
| 0.1.1 | Listed the authors. |
| 0.1.0 | First release. macmon and wired memory moved from Power. |

Full notes are on the [releases page][releases].

## Sample events

The Pack ships one sample file for each Pipeline. Each event is a capture
from its Source on a reference Mac, before any Pipeline. Only the host name,
macmon path, dates, and the `__metadata` field were changed.

## Authors

- Jacob P Evans - <jevans@visicoretech.com>
- VisiCore Tech - <CriblPacks@VisiCoreTech.com>

## Support

### Community Built

This pack is provided as a community contribution by VisiCore Tech and is
supported on a best-effort basis. It does not carry an official support
commitment from Cribl.

## Contributing to the Pack

To report an issue, request an enhancement, or contribute, please open an
issue or pull request in the [GitHub repository][repo], or connect with
**VisiCore Tech** on [Cribl Community Slack][slack] or at
<CriblPacks@VisiCoreTech.com>.

## License

This pack is licensed under the [Apache License 2.0][license].

[core]: https://github.com/vct-cribl/vct-visicore-edge-the-mac-pack-io
[macmon]: https://github.com/vladkens/macmon
[repo]: https://github.com/vct-cribl/vct-visicore-edge-the-mac-pack-gpu-io
[releases]: https://github.com/vct-cribl/vct-visicore-edge-the-mac-pack-gpu-io/releases
[slack]: https://cribl-community.slack.com
[badge-ci]: https://github.com/vct-cribl/vct-visicore-edge-the-mac-pack-gpu-io/actions/workflows/pr-checks.yml/badge.svg?branch=main
[ci]: https://github.com/vct-cribl/vct-visicore-edge-the-mac-pack-gpu-io/actions/workflows/pr-checks.yml
[badge-release]: https://github.com/vct-cribl/vct-visicore-edge-the-mac-pack-gpu-io/actions/workflows/release.yml/badge.svg
[release-wf]: https://github.com/vct-cribl/vct-visicore-edge-the-mac-pack-gpu-io/actions/workflows/release.yml
[badge-latest]: https://img.shields.io/github/v/release/vct-cribl/vct-visicore-edge-the-mac-pack-gpu-io
[latest]: https://github.com/vct-cribl/vct-visicore-edge-the-mac-pack-gpu-io/releases/latest
[badge-license]: https://img.shields.io/github/license/vct-cribl/vct-visicore-edge-the-mac-pack-gpu-io
[license]: https://github.com/vct-cribl/vct-visicore-edge-the-mac-pack-gpu-io/blob/main/LICENSE
