# DIT-01: free PC hardware testing from a USB stick

Vietnamese version: [INTRO.vi.md](INTRO.vi.md). More detail: [README.md](README.md).

DIT-01 is a hardware test for PCs. The PC boots from a USB stick, DIT-01 loads into RAM, then puts a heavy load on the CPU, RAM, graphics card (GPU + VRAM) and NVMe SSDs. While it runs, every result is checked bit for bit.

Use it for burn-in and acceptance checks: newly built PCs, used parts, machines back from repair, and machines that fail "only sometimes".

- PASS only when every result matches, bit for bit, an answer worked out separately. No tolerance, no sampling.
- When something is wrong, it shows which part: CPU, RAM, GPU, VRAM, the PCIe link to the GPU, SSD... The failing part turns red on screen.
- Six tests: CPU + RAM, CPU + SSD, GPU + VRAM, CPU AVAIL / POWER, SYSTEM POWER and COMBINED STRESS (everything at once).
- GPUs: NVIDIA from GTX 900 to current RTX, AMD Radeon, Intel Arc and integrated graphics.
- Screens in English or Vietnamese, with a mouse or a keyboard.

Free for everyone, shops and businesses included. No modifying, reselling or reverse engineering.

Vibe-coded: most of the code was written by AI assistants (ChatGPT, Claude and Copilot), directed by the author.

Quick start:

1. Download the ISO and write it raw to a USB stick of 4 GB or more (Rufus in DD Image mode or balenaEtcher; not Ventoy). This erases the stick.
2. Boot the PC from the stick, pick a test, press START.
3. Find the results on the stick's DIT-RESULTS partition.

The full guide is in the README (English and Vietnamese) that comes with the download.

Download (v1.2.071, the first public release): https://github.com/baodaicse/PC-DIT/releases

This is the first release and still a work in progress. No warranty. Feedback is welcome in the comments.
