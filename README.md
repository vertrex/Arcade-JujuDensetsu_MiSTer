# Toki / JuJu Densetsu — PCB-derived FPGA core

The current core for **MiSTer and Analogue Pocket** is based on the original
Seibu-designed Toki PCB. It follows the 18-sheet schematic and uses
logic-analyzer captures to check the behavior of the original chips. MAME is a
reference for game behavior and ROM sets, not the design for the video and
sprite pipelines.

This repository preserves the PCB-derived implementation as reviewed and
built. It is a reconstruction of observed behavior, not a transistor-level
replica. The [core documentation](tokipcb/README.md) maps RTL files to
schematic sheets and explains the FPGA-specific timing and memory changes.

## Which version?

- **Current PCB-derived version:** [`tokipcb/`](tokipcb/), tagged [`pcb`](https://github.com/vertrex/Arcade-JujuDensetsu_MiSTer/tree/pcb).
- **Original MAME-based version:** unchanged on the [`mame` branch](https://github.com/vertrex/Arcade-JujuDensetsu_MiSTer/tree/mame).
  Its source, documentation and releases are also kept under
  [`legacy/mame/`](legacy/mame/).

## Build the PCB version

The archived `tokipcb/` tree is an exact copy of `cores/tokipcb` from
[JTcores commit `7776f6b3`](https://github.com/vertrex/jtcores/commit/7776f6b3cebf5f66af21a260c2d6b11d0b82c5ab),
based on upstream `bc6f05dfbfc7e808ab1f1cd220681c57b44c3fc5`. This repo
preserves the core source and tests; build them from that pinned JTcores
checkout, which also pins the framework, target code and dependencies.

```sh
git clone --branch tokipcb-release https://github.com/vertrex/jtcores.git jtcores-tokipcb
cd jtcores-tokipcb
git checkout --detach 7776f6b3cebf5f66af21a260c2d6b11d0b82c5ab
git submodule update --init --recursive modules/fx68k modules/jt6295 modules/jtopl
source ./setprj.sh
jtcore tokipcb -t mister --nodbg
jtcore tokipcb -t pocket --nodbg
```

The reference builds used Quartus Prime Lite 17.0. If the JTcores release
branch goes away, check out the upstream base above in a fresh JTcores clone
and copy this repository's `tokipcb/` to `cores/tokipcb/` there. That builds
the preserved core without needing the release branch.

Generate metadata and packed ROMs with
`jtframe mra tokipcb --nodbg --path /path/to/mame-zips`. On MiSTer the new
MRA expects `jttokipcb.rbf`; on Pocket use the assets generated for
`jttokipcb`, not the legacy `jttoki` ROM packing. No game ROMs or new
bitstreams are included. The historical releases under `legacy/mame/` are
for the old core only.

The PCB snapshot retains its GPL-3.0 license and source notices. The
historical version retains its [original license](legacy/mame/LICENSE).
