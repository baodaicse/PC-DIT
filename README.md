# PC-DIT: DIT-01, a bootable hardware test for PCs

DIT-01 tests PC hardware from a USB stick. The PC boots from the stick and DIT-01 loads itself into RAM. Then it puts
the CPU, RAM, graphics cards (GPU + VRAM) and NVMe SSDs under heavy load, and checks that every result is exactly
right. It is made for burn-in and acceptance tests: new builds, used parts, repaired machines, and PCs that crash
"only sometimes".

Vietnamese version: [README.vi.md](README.vi.md).

> **Vibe-coded project.** Most of DIT-01's code was written by AI assistants (ChatGPT, Claude and Copilot), directed by
> the author. Each release is checked with automated tests and booted in a virtual machine (QEMU) with Secure Boot;
> earlier versions also ran on real PCs. Read the limits below before you rely on it.

This repository holds only text pages: this README, a short introduction ([INTRO.md](INTRO.md)) and their Vietnamese
versions. The downloads are under **[Releases](../../releases)**. DIT-01's source code is not published.

## Download

Each release has:

| File | What it is |
|---|---|
| `dit-01-noble-amd64-nvidia-gui.iso` | The bootable ISO, **GUI edition** (graphical screens, mouse or keyboard) |
| `dit-01-noble-amd64-nvidia-gui.iso.sha256` | Its SHA-256 checksum |
| `README.md`, `README.vi.md` | The full guide (English, Vietnamese); also inside the ISO |
| `NVIDIA-DRIVER-LICENSE.txt`, `THIRD-PARTY-NOTICES.txt`, `RUST-STDLIB-NOTICES.html`, `PACKAGES.txt` | Licenses and the package list; also inside the ISO |

## Quick start

1. **Check the download.** Windows PowerShell: `Get-FileHash .\dit-01-noble-amd64-nvidia-gui.iso -Algorithm SHA256`.
   The value must equal the one in the `.sha256` file.
2. **Write the ISO to a USB stick (4 GB or larger) as a raw image.** Rufus: choose **"Write in DD Image mode"** when it
   asks. balenaEtcher and `dd` also work. Do **not** use Ventoy or Rufus "ISO Image mode". Writing erases the stick.
3. **Boot the PC from the stick** (boot menu: often F8, F11, F12 or Esc). UEFI with Secure Boot on or off, or legacy
   BIOS. Pick a test, check its settings, press **START**.
4. **Read the results** on the stick's **DIT-RESULTS** partition (FAT32): `fail-summary.csv` (one row per run, opens in
   Excel) and the full reports in `runs/`. Never format that partition.

If the screen stops responding, **Alt+F2** opens a rescue console and **Alt+F1** goes back.

## The tests

| Test | What it loads and checks |
|---|---|
| **CPU + RAM** | Fills almost all free RAM with test patterns and checks every word; CPU compute checks (FMA/AVX, integer, AES) against known answers |
| **CPU + SSD** | Writes a temporary test file into the existing file system of each NVMe SSD, reads it back and checks it exactly, then deletes it |
| **GPU + VRAM** | Fills the VRAM and checks it; matrix work on the GPU whose whole output is checked against a separate CPU computation |
| **CPU AVAIL / POWER** | Fast CPU load changes, checking every step, to catch CPUs and VRMs that fail when the load changes |
| **COMBINED STRESS** | Everything at once, plus a data chain SSD → RAM → PCIe → GPU → CPU where one wrong bit changes everything after it |
| **SYSTEM POWER** | CPU and every GPU at full power together, each checking its own results |

**How PASS works:** every result must match, bit for bit, an answer that was worked out separately. No tolerance, no
sampling. Speed, load and temperature are shown but never decide PASS or FAIL. Each error is counted in the part where
it was seen: CPU, RAM, Link-GPU n (the PCIe path), GPU n, VRAM n, SSD n, and so on. Hardware events from the system
(GPU driver errors and resets, PCIe AER, machine checks, NVMe SMART) go into the report too.

## What you need

- A 64-bit x86 PC (Intel or AMD), UEFI or legacy BIOS. 8 GB of RAM or more is recommended.
- A Full HD screen for the GUI (smaller screens get a scaled GUI; below 1024×576 the text menu starts). A keyboard, a
  mouse, or both.
- GPUs: NVIDIA from GTX 900 to current RTX through CUDA (driver 580.196.07 inside the ISO); AMD Radeon and Intel
  Arc/integrated through Vulkan (Mesa).
- SSD tests: NVMe SSDs that already hold an ext4, NTFS or exFAT file system with free space.

## Safety

- Only CPU + SSD and COMBINED write to the PC's disks: one temporary test file per chosen NVMe SSD, deleted at the end.
  They never format a drive. The separate **Format SSD** tool erases a whole drive, only after you type the last 4
  characters of its serial number.
- These are stress tests: a weak part may fail during the test. Temperature limits are off by default; make sure the
  cooling works. Back up important data before testing a drive.
- SYSTEM POWER and COMBINED's POWER phase raise the GPU power limit to the card's maximum and lock the memory clock;
  both are put back at the end, and a restart clears them too.

## Limits

- The newest release has been checked with automated tests and in a virtual machine, not yet on real hardware.
- AMD GPUs have run on one card model so far; Intel GPUs not yet on real hardware.
- Not tested: display outputs, USB, network, Wi-Fi, audio, fans, SATA drives and hard disks.
- A PASS covers that run on the parts tested. It is not a certificate or a guarantee.

## Terms of use

DIT-01 © 2026 DIT-01. All rights reserved.

- **Free of charge** for everyone, including shops and businesses.
- You may share unchanged copies of a release, only together with all of its files.
- You may not modify the ISO or DIT-01's programs, sell DIT-01 or include it in a paid product, or reverse engineer
  DIT-01's programs, except where the law allows it regardless.
- **No warranty.** Use it at your own risk.
- Third-party parts (Ubuntu packages, the NVIDIA driver, Rust libraries, fonts) keep their own licenses: see the
  license files in each release. DIT-01 is not made, endorsed or supported by Canonical, NVIDIA, AMD or Intel.

The full guide, with every setting, the verdicts and the system inside the ISO, is `README.md` in each release.
