# TRS-80 Color Computer 3 for KriSTer (AMD Kria KV260)

KV260 port of **TRS-80 Color Computer 3** (`coco3`) built on the [`KriSTer-devel`](https://github.com/KriSTer-devel) FPGA framework.

## Verification Status

- **Category:** Computer
- **Status:** **BUILT — BITSTREAM READY (AWAITING LIVE HDMI TEST)**
- **Live HDMI Output:** 26,266 LUTs (22.4%), 51 BRAMs, 61 URAMs; pending live HDMI capture
- **Test Media:** Pending live KV260 HDMI verification *(no ROMs or BIOS files are included in this repository)*
- **PLL:** VCO `1489.062 MHz` (err `0.0076%`)

## Upstream Attribution

- **Upstream MiSTer Core:** [https://github.com/MiSTer-devel/CoCo3_MiSTer](https://github.com/MiSTer-devel/CoCo3_MiSTer)
- **Upstream Commit:** `8b8cf72d1fb4`

## Repository Layout

- `rtl/` — KV260-ported HDL sources (`pll.sv`, `emu_patched.sv`, `kv260_core_emu_adapter.sv`, and Vivado-patched upstream RTL)
- `kv260/` — Portable Vivado 2024.1 build Tcl (`build_coco3_kv260.tcl`), clock-domain constraints (`core_async_clks.xdc`), drop-in core manifest (`coco3.kvcore`), and `manifest.json`

## Building & Deploying

1. Clone the shared KriSTer base repositories alongside this core:
   ```bash
   git clone https://github.com/KriSTer-devel/Template_KriSTer.git
   git clone https://github.com/KriSTer-devel/Main_KriSTer.git
   git clone https://github.com/KriSTer-devel/CoCo3_KriSTer.git
   ```
2. Clone the upstream MiSTer core at commit `8b8cf72d1fb4`:
   ```bash
   git clone https://github.com/MiSTer-devel/CoCo3_MiSTer.git CoCo3_KriSTer/upstream
   git -C CoCo3_KriSTer/upstream checkout 8b8cf72d1fb4
   ```
3. Run Vivado 2024.1 in batch mode:
   ```bash
   export KRISTER_TEMPLATE_DIR="$(pwd)/Template_KriSTer"
   export UPSTREAM_CORE_DIR="$(pwd)/CoCo3_KriSTer/upstream"
   vivado -mode batch -source CoCo3_KriSTer/kv260/build_coco3_kv260.tcl
   ```
4. Deploy the generated `.bit.bin` and `kv260/coco3.kvcore` using `Main_KriSTer` (`kv260-hps-daemon` / `kv260-menu`), providing your own legally obtained ROMs on `/media/fat/games`.

## License & Media Policy

This repository contains **source code only**. No copyrighted ROMs, BIOSes, bitstreams, or screenshots are distributed here. Upstream RTL retains its original open-source license from `https://github.com/MiSTer-devel/CoCo3_MiSTer`.
