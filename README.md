# VODKA for CachyOS: Ryzen 5 5600X + Radeon RX 6700 XT

A conservative Linux launch profile for CachyOS x86-64 systems with a Ryzen 5
5600X, Radeon RX 6700 XT (12 GB VRAM), and 48 GB RAM. This community package is
based on VODKA v0.7.5 and includes the prebuilt Linux/AMD archive; game files
are not included.

## Download

Get the hardware-targeted archive and checksum from the
[v0.7.5 CachyOS release](https://github.com/nguyenbh295/vodka-for-cachyos-amd/releases/tag/v0.7.5-cachyos-5600x-6700xt):

- [Linux/AMD archive](https://github.com/nguyenbh295/vodka-for-cachyos-amd/releases/download/v0.7.5-cachyos-5600x-6700xt/vodka-v0.7.5-linux-amd-optimized-5600x-6700xt.tar.gz)
- [SHA-256 checksum](https://github.com/nguyenbh295/vodka-for-cachyos-amd/releases/download/v0.7.5-cachyos-5600x-6700xt/vodka-v0.7.5-linux-amd-optimized-5600x-6700xt.tar.gz.sha256)

Verify and install:

```bash
sha256sum -c vodka-v0.7.5-linux-amd-optimized-5600x-6700xt.tar.gz.sha256
tar -xzf vodka-v0.7.5-linux-amd-optimized-5600x-6700xt.tar.gz
cd vodka-v0.7.5-linux-amd
./linux/install.sh
```

In the launcher, select your legally obtained game installation and follow the
setup checks. The CLI setup check is `./linux/setup.sh --check`.

## Hardware-specific choices

- The launcher lets Mesa RADV, VKD3D-Proton, DXVK, and Proton choose their
  runtime defaults. It does not force a CPU topology, submission-thread count,
  shader debug flags, or fixed VRAM/system-memory caps.
- For a 12 GB GPU, `LARP_KEPT_MIPS_MB` is left unset so VODKA uses its automatic
  texture-retention cache (128–512 MiB). The larger 1024–2048 MiB settings are
  intended for GPUs with 16–32 GB VRAM.
- The launch script enables Proton's FSR4 upgrade only for detected RDNA 4
  hardware; it does not force that path on the RX 6700 XT (RDNA 2).
- 48 GB of system RAM is not capped or otherwise reserved by this profile.

The archive also fixes a Bash syntax error in the launcher script. These
changes favor compatibility over speculative tweaks; they are not a benchmark
or a guarantee of a particular frame rate. Results depend on game settings,
resolution, driver, Proton version, and the game build. Use in-game settings
and upscaling options, when available, to tune for your target.

## Requirements

- CachyOS or another x86-64 Linux distribution with Mesa RADV/Vulkan
- `umu-launcher` (`umu-run`) and GE-Proton 11-16 or newer
- `curl` and `cabextract` for the optional shader compiler setup
- The game installation and any required runtime files supplied separately

See the bundled `README-LINUX-AMD.md` for general Linux setup details.

## Integrity

SHA-256:

```text
fbb2c3d1dfe2a56ac745a76b5e3a5b132e53d8bff0cad8ec968c8b97ee4fde21  vodka-v0.7.5-linux-amd-optimized-5600x-6700xt.tar.gz
```
