# Real-Time Live Video Edge-Detection Pipeline on Xilinx Zybo Z7 FPGA

A hardware-verified **streaming Canny-style edge-detection system** in SystemVerilog running on a **Digilent Zybo Z7-10 (`xc7z010clg400-1`)** FPGA. It processes **live HDMI video (800x600@60 in -> 320x240 BRAM frame store -> 640x480@60 out, one pixel per clock)** as well as **JTAG-uploaded photos**, supervised by an on-chip **PicoRV32 (RV32I) RISC-V SoC** over APB3 and verified on silicon with a **16-probe Vivado Integrated Logic Analyzer (ILA)**.

Full course report: **[report/VL401_G07_P07.pdf](report/VL401_G07_P07.pdf)** · Demo & live-webcam guide: **[docs/DEMO_GUIDE.md](docs/DEMO_GUIDE.md)** · ILA guide: **[docs/ILA_CAPTURE.md](docs/ILA_CAPTURE.md)** · Vivado GUI rebuild: **[docs/VIVADO_GUI_GUIDE.md](docs/VIVADO_GUI_GUIDE.md)**

---

## Zybo Z7-10 Live Video & FPGA Architecture (Central Focus)

```
Live Mode (make live, Zybo Z7-10):
  Laptop/Camera --HDMI RX (J10, 800x600@60, 40 MHz)--> dvi2rgb --> rx_timing (RGB->Gray)
      --> rx_downscale (2.5:1 to 320x240 + 64-word XPM async FIFO CDC) --+
                                                                         v
Still Mode (JTAG-AXI):                                            320x240 BRAM Frame Store
  Laptop --JTAG--> jtag_axi_master --> axi_bram_ctrl -------------------+
                                                                         | (2x upscale to 640x480@60)
                                                                         v
  Monitor <--HDMI TX (J11, 25.179 MHz)-- rgb2dvi <-- edge_video <-- edge_pipeline (Gaussian -> Sobel -> NMS -> Double Threshold)
                                                         ^               |
                                                         |         APB3 (thresholds, edge_cnt, 64-bin histogram)
                                                         +--------- PicoRV32 (RV32I) SoC + 8 KB RAM
```

### Live Video Processing (`LIVE_RX=1` on Zybo Z7-10)
- **HDMI RX Front-End (`rtl/video/zybo_hdmi_top.sv`, `rtl/video/rx_timing.sv`, `third_party/dvi2rgb`):** Receives 800x600@60 DVI/HDMI video on **J10** at 40 MHz using a 200 MHz `PLLE2_BASE` `IDELAYCTRL` reference clock and custom 800x600 EDID (`dgl_800x600.data`), converting RGB to 8-bit grayscale via `(77*R + 150*G + 29*B) >> 8`.
- **Clock-Domain Crossing & Downscaler (`rtl/video/rx_downscale.sv`):** Performs 2.5:1 nearest-neighbor decimation (`320x240`) and packs 4 pixels per 32-bit word across the asynchronous **40 MHz RX -> 25.179 MHz pixel clock** boundary using a 64-word distributed-RAM `xpm_fifo_async` (`set_clock_groups -asynchronous` in `fpga/zybo_z7_live_rx.xdc`).
- **Streaming Edge Pipeline (`rtl/top.sv`):** 2x upscales the frame store to 640x480@60 (`vga_timing.sv`, 800x525 raster at 25.178571 MHz) and executes 3x3 Gaussian blur, hand-HLS multiplierless Sobel (`|Gx| + |Gy|`, 8 adders, II=1), **Espresso-minimized** gradient direction decoder (`rtl/dir_decide.sv`, 4 terms / 10 literals), raster non-maximum suppression (`rtl/dirnms.sv`), and double-threshold classification + 64-bin histogram (`rtl/classify_hist.sv`) with **2,415 clocks (~3.02 lines)** alignment latency.
- **Board Controls (`fpga/zybo_z7_hdmi.xdc`):**
  - `SW1:SW0`: Display mode (`00` original, `01` Gaussian-smoothed, `10` strong edges, `11` weak/strong class map)
  - `SW3:SW2`: Threshold presets (`80/200`, `20/40`, `160/400`, `300/700`) read by PicoRV32 firmware (`fw/src/main.c`)
  - `BTN1`: Toggle built-in checker pattern vs. frame store; `BTN2`: Toggle live HDMI-in source (live build); `BTN0`: Reset
  - `LD0`–`LD3`: MMCM lock, active video, frame heartbeat, live HDMI-in active (or alignment fault in still build)

---

## Hardware Evidence on Zybo Z7-10

| Zybo Z7-10 HDMI Output (`report/monitor.jpg`) | Vivado ILA On-Chip Capture (`report/ila_fig.png`) |
| :---: | :---: |
| ![Monitor Output](report/monitor.jpg) | ![ILA Capture](report/ila_fig.png) |
| *640x480@60 HDMI TX output driven by the Zybo Z7-10* | *16-probe (107-bit, 4096-sample) `u_ila_pixel` capture at row 240, 0 mismatches vs. golden model* |

![Pipeline Stages](report/stages.png)
*8-stage pipeline progression from grayscale input to Gaussian, Sobel $G_x/G_y$, $|G_x|+|G_y|$, direction sectors, NMS, and classified edges.*

---

## FPGA Resource Utilization & Verification Summary

- **Core (`edge_pipeline`, OOC `xc7z010clg400-1`):** 2,108 LUT / 3,080 FF / 6 RAMB18 (3 BRAM tiles) / 0 DSP (vs. 80 RAMB36 / 10 DSP for the reference adaptive-Otsu frame-buffered engine, which exceeds Zybo Z7-10 BRAM capacity).
- **Full Zybo Z7-10 Still/SoC Build:** 7,912 LUT, 24 RAMB36, 7 RAMB18; post-route setup slack **+8.056 ns**, hold slack **+0.022 ns**, 0 failing endpoints.
- **ILA Verification (`make ila`):** 16 probes (`sof`, `sde`, `eol`, `gray[7:0]`, `sobel_valid`, `sobel_mag[10:0]`, `sobel_dir[1:0]`, `cv`, `cs`, `ce`, `cx[9:0]`, `cy[8:0]`, `cls[1:0]`, `lo`, `hi`, `running_edges[19:0]`), 4,096 samples triggered on row 240 — all 3,260 captured output pixels match `model/golden.py` with 0 mismatches.
- **Bit-Exactness & Formal Verification:** 33 full 640x480 frames (29.75M pixels, 0 mismatches), 4.17M exhaustive direction combinations, 7 RTL scoreboard mutants caught, PicoRV32 SoC acceptance tests, NuSMV CTL proofs (`vga_timing`, `ctrl_sync`, `otsu_ctrl`), and SymbiYosys BMC + $k$-induction.

---

## Quick Start (Zybo Z7-10)

### 1. Live Webcam / HDMI-In Mode (`P7_BOARD=zybo_z7 P7_LIVE=1`)

```bash
# Build live HDMI RX -> Edge Pipeline -> HDMI TX bitstream (Vivado 2024.2)
make live

# Simulate RX timing + 2.5:1 downscaler + async FIFO CDC
make live-sim

# Program the Zybo Z7-10 over JTAG
vivado -mode batch -source scripts/program_live.tcl

# On laptop: feed webcam full-screen to the FPGA HDMI RX (J10, 800x600@60)
python3 scripts/live_camera.py
```

### 2. Still-Image JTAG Upload + PicoRV32 SoC + ILA Capture

A hardware-verified Zybo Z7-10 bitstream is also included in [release/zybo_z7_v1/zybo_edge_hdmi.bit](release/zybo_z7_v1/zybo_edge_hdmi.bit).

```bash
# Build still-image bitstream or ILA-instrumented bitstream
P7_BOARD=zybo_z7 vivado -mode batch -source scripts/build_hdmi.tcl
make ila

# Program Zybo Z7-10 (still image) & upload photo + RV32 firmware over JTAG
P7_BOARD=zybo_z7 P7_HW_DEBUG=1 vivado -mode batch -source scripts/program_hdmi.tcl
python3 scripts/fpga_image.py send my_photo.jpg
python3 scripts/fpga_image.py threshold 30 90

# Capture live ILA waveforms on row 240 (opens Vivado Hardware Manager GUI)
P7_BOARD=zybo_z7 vivado -mode gui -source scripts/ila_capture.tcl -tclargs capture 240
```

### 3. Simulation & Formal Verification (No Hardware Needed)

```bash
python3 -m venv build/venv && build/venv/bin/pip install -r requirements-verification.txt
make verify      # unit benches, stress, core regression, video regression, RV32 SoC test, CTL proofs
make espresso    # regenerate rtl/dir_decide.sv via PyEDA Espresso
make study       # adaptive-Otsu & baseline comparison
```

*(Original Digilent Zybo is also supported via `P7_BOARD=zybo`.)*

---

## Repository Map

| Path | Contents |
|---|---|
| `rtl/` | Streaming core: `linebuf`, `gauss`, `sobel`, `dir_decide` (Espresso), `dirnms`, `classify_hist`, `apb_regs`, `vga_timing`, `top`, streaming `otsu_stream`/`otsu_ctrl` |
| `rtl/video/` | Zybo Z7 HDMI top (`zybo_hdmi_top`), `rx_timing`, `rx_downscale` (XPM async FIFO), `frame_store`, `edge_video`, `video_soc`, `video_delay` |
| `rtl/soc/`, `fw/` | PicoRV32 RV32I SoC (`cpu_subsys`, `soc_ram`) and 600-byte C firmware |
| `fpga/` | Pin and timing constraints (`zybo_z7_hdmi.xdc`, `zybo_z7_live_rx.xdc`, `zybo_hdmi.xdc`) |
| `scripts/` | Vivado build/program/ILA Tcl flows (`build_hdmi.tcl`, `ila_insert.tcl`, `ila_capture.tcl`), JTAG uploader (`fpga_image.py`), live webcam feed (`live_camera.py`), regressions |
| `release/zybo_z7_v1/` | Hardware-verified Zybo Z7-10 still-image bitstream |
| `report/` | Course report (`VL401_G07_P07.pdf` / `.tex`) and hardware/pipeline figures (`monitor.jpg`, `ila_fig.png`, `stages.png`, `views.png`) |
| `model/`, `tb/` | Bit-exact Python/NumPy golden model, test corpus, unit/system/video/SoC/SVA testbenches |
| `formal/`, `logic/`, `hls/` | NuSMV CTL proofs, SymbiYosys `.sby` properties, Espresso/BDD/QM logic studies, hand-HLS scripts |
| `third_party/` | Digilent `rgb2dvi` & `dvi2rgb` (BSD-style) and PicoRV32 (ISC) with original licenses |
| `docs/` | `DEMO_GUIDE.md`, `ILA_CAPTURE.md`, `VIVADO_GUI_GUIDE.md`, `FINAL_REPORT.md`, `CORE_RTL_REVIEW.md`, `VIVA_GUIDE.md` |
