# StressLab

A one-file browser benchmark and stress test for **CPU, GPU, RAM, NPU and storage**, with a hardware scanner. It was built to run on a low-spec Chromebook test bench: no install, no server, no Linux container. Just open `index.html` in Chrome.

![tabs](https://img.shields.io/badge/tabs-Overview%20·%20Scan%20·%20Benchmarks%20·%20Stress%20·%20History-38bdf8)

## Running it on a Chromebook

1. Download `index.html` (or the whole repo as a ZIP) to **Downloads**.
2. Open the **Files** app and double-click `index.html`. It opens in Chrome as a `file://` page.
3. Click **▶ Run full benchmark**, or open the **Stress test** tab.

You can also host it on GitHub Pages (Settings → Pages → deploy from `main`) and open it from any device.

> On machines with 4 GB of RAM or less, low-memory mode turns on by itself: test buffers drop to 64 MB and the RAM stress default drops to 256 MB, so the tab doesn't get killed.

## What it tests

| Component | Benchmark | API |
|---|---|---|
| **CPU** | Integer (xorshift and multiply), floating-point (8 independent multiply-add chains), and a 2M prime sieve. Each runs on one core, then on every core, and multi-core scaling is reported. | Web Workers |
| **GPU** | Compute throughput in GFLOPS (FMA shader), VRAM copy bandwidth, and a 1280×720 raymarching render test with a fixed amount of work per pixel. | WebGPU and WebGL2 |
| **RAM** | Read, write, memcpy and scale bandwidth, plus a pointer-chasing latency sweep from 16 KB to 32 or 64 MB. The jumps in latency show where the L1, L2 and L3 cache boundaries are. | Typed arrays in a worker |
| **NPU / AI** | An 8-layer MLP (128×512 · 512×512 matmul + ReLU), run on the `npu`, then `gpu`, then `cpu` WebNN context. It tries fp16 first on the NPU and GPU, and reports whether the NPU is actually faster than the CPU. | WebNN |
| **Storage** | Sequential write and read through OPFS, falling back to IndexedDB (OPFS is blocked on `file://`). | OPFS and IndexedDB |

### Hardware scan
Logical cores, architecture, device memory, JS heap limit, GPU renderer and vendor (WebGL and WebGPU adapter info, FP16 support, limits), which WebNN devices are available, display resolution and measured refresh rate, HDR and P3 support, storage quota, battery, network, which 4K codecs decode in hardware and which in software, and which device APIs exist (Web Serial, WebUSB and WebHID, handy for Teensy and ESP32 work).

Browsers hide the exact CPU model. To fill it in, paste the `cpuinfo`, `meminfo` and `lsb-release` entries from **chrome://system**, or the output of `lscpu`, into the box on the Scan tab. The app pulls out the CPU model, thread count, vector instruction set, total RAM, ChromeOS board name and OS version.

### Stress test
- Runs CPU (all cores), GPU (WebGPU compute plus the WebGL raymarcher), RAM and NPU together or in any combination, for 1 minute up to 1 hour, or until you stop it.
- Plots each component as a percentage of its own baseline (seconds 4 to 14). A line sinking below the red 85% guide means **thermal throttling**.
- The RAM load writes a pattern and verifies it on every pass, and counts **memory errors**.
- Watches the OS's **Compute Pressure** state (nominal, fair, serious or critical), battery drain, and GPU device-lost or context-lost events.
- Verdicts: **PASS** (no dip below 85%), **THROTTLED** (a dip below 85%), **FAIL** (memory errors, a GPU reset, or a crashed worker).

## Scores
`score = 1000 × measured ÷ reference`, where the reference is roughly an entry-level Chromebook (Celeron N4500, Intel UHD, LPDDR4, eMMC). For latency the ratio is inverted. The overall score is the geometric mean of every component that ran. If a component is unavailable (for example, WebNN is turned off), it is left out rather than counted as zero. The reference values sit in the `REF` table at the top of the script if you want to recalibrate.

The scores are useful for comparing machines in the same browser. They don't match Geekbench or 3DMark numbers.

## Enabling the NPU test
WebNN may be behind a flag depending on your Chrome version:
`chrome://flags/#web-machine-learning-neural-network` → **Enabled** → relaunch.
A browser can accept an NPU context and still run the work on the CPU or GPU. The NPU card says when the "NPU" result is no faster than the CPU.

## Results
- **Export JSON** downloads the full scan, raw results and stress-test samples.
- **Copy summary** copies a plain-text summary to the clipboard.
- **History** keeps the last 50 runs in this browser's localStorage.
