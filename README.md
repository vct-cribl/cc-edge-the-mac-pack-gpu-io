# VisiCore - The Mac Pack Extension (GPU)

[![PR checks][badge-ci]][ci] [![Release][badge-release]][release-wf]
[![Latest release][badge-latest]][latest] [![License][badge-license]][license]

**Apple silicon GPU, power and memory telemetry for Cribl Edge.**

This extension adds two Pipelines to a Cribl Edge Node on macOS. They shape
GPU, power, temperature and wired memory samples from two Exec Sources that
you create. It works beside [VisiCore - The Mac Pack][core].

Exec Sources run commands, so this extension ships on GitHub only. It is
not in the Cribl Packs Dispensary.

## Who should use it

Use it when you run GPU work on Apple silicon Macs, such as local AI models,
and want to watch GPU load, power draw, temperatures and wired memory.

## Before you install

- Cribl Edge 4.16 or later on an Apple silicon Mac.
- [macmon][macmon] installed for the macmon Source, for example with
  `brew install macmon`.
- Permission to create Exec Sources on the Edge Node.

## Install

1. Download the latest `.crbl` file from the [releases page][latest].
2. In Cribl Edge, open **Processing → Packs**, select **Add Pack**, then
   **Import from file**, and choose the file.
3. Commit and deploy.

## How to use

1. Create an Exec Source for each command below, with the Source ID in the
   table. Paste the command from the file in `default/exec/`.
2. On each Source, add a field named `datatype` with the value in the table.
3. Send the Sources to this Pack with QuickConnect or a Route.
4. Commit, deploy, and check the events in a live capture.

| Source ID | Command file | `datatype` | Suggested interval |
| --- | --- | --- | --- |
| `vct_in_macos_macmon` | `macos-macmon.cmd` | `macos_macmon` | 60 seconds |
| `vct_in_macos_wired_memory` | `macos-wired-memory.cmd` | `macos_wired_memory` | 60 seconds |

The macmon command uses the path `/run/current-system/sw/bin/macmon`. Change
it to where macmon is on your Mac, such as `/opt/homebrew/bin/macmon`.

## What you get

| Pipeline | What it adds |
| --- | --- |
| `vct_macos_macmon` | GPU use, power per rail, temperatures and RAM, as metrics |
| `vct_macos_wired_memory` | Wired memory, the GPU wired limit, and their ratio |

The wired memory ratio is 0 when the Mac has no GPU wired memory limit set.

## Routes and fields

Each Route matches one `datatype` and sends events to the Pipeline with the
same name. Every Pipeline sets these fields:

- `sourcetype`: kept if the Source sets it, otherwise copied from `datatype`.
- `index`: the `vct_index_metrics` Pack variable, `mac_perf` by default.
- `metadata.version`: `1.10.0`, the OCSF version.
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
| 0.1.0 | First release. macmon and wired memory moved from Power. |

Full notes are on the [releases page][releases].

## Sample events

The Pack ships one sample file for each Pipeline. Each event is a capture
from its Source on a reference Mac, before any Pipeline. Only the host name,
dates, and the `__metadata` field were changed.

## Author

VisiCore Tech - <CriblPacks@VisiCoreTech.com>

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

[core]: https://github.com/jpe-cribl/cc-edge-the-mac-pack-io
[macmon]: https://github.com/vladkens/macmon
[repo]: https://github.com/vct-cribl/cc-edge-the-mac-pack-gpu-io
[releases]: https://github.com/vct-cribl/cc-edge-the-mac-pack-gpu-io/releases
[slack]: https://cribl-community.slack.com
[badge-ci]: https://github.com/vct-cribl/cc-edge-the-mac-pack-gpu-io/actions/workflows/ci-gate.yml/badge.svg?branch=main
[ci]: https://github.com/vct-cribl/cc-edge-the-mac-pack-gpu-io/actions/workflows/ci-gate.yml
[badge-release]: https://github.com/vct-cribl/cc-edge-the-mac-pack-gpu-io/actions/workflows/release.yml/badge.svg
[release-wf]: https://github.com/vct-cribl/cc-edge-the-mac-pack-gpu-io/actions/workflows/release.yml
[badge-latest]: https://img.shields.io/github/v/release/vct-cribl/cc-edge-the-mac-pack-gpu-io
[latest]: https://github.com/vct-cribl/cc-edge-the-mac-pack-gpu-io/releases/latest
[badge-license]: https://img.shields.io/github/license/vct-cribl/cc-edge-the-mac-pack-gpu-io
[license]: https://github.com/vct-cribl/cc-edge-the-mac-pack-gpu-io/blob/main/LICENSE
