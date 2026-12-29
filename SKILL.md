---
name: anyvm
version: "1.8.3"
description: "Run, manage, debug, and test/build/run code inside BSD, Illumos, Linux, Android, GNU Hurd, Plan 9, ReactOS, and LiberNT VMs with anyvm + QEMU. Covers FreeBSD, HardenedBSD, HyprBSD, OPNsense, GhostBSD, MidnightBSD, NextBSD, OpenBSD, NetBSD, DragonFlyBSD, Solaris, OmniOS, OpenIndiana, Tribblix, Haiku, Ubuntu, Debian, Rocky Linux, AlmaLinux, openEuler, Alpine, BlissOS, GNU Hurd, Plan 9 (9front), ReactOS, and LiberNT across x86_64, i386, aarch64, riscv64, sparc64, powerpc64, powerpc, s390x, loongarch64, and alpha. Use when the user is writing code that must compile, run, or be tested on one of these operating systems or CPU architectures, needs to reproduce a platform-specific bug, checks cross-platform or cross-architecture portability, or wants to start, SSH into, port-forward, or share folders with such a VM."
argument-hint: 'anyvm freebsd, anyvm openbsd debug networking, anyvm start ubuntu vm'
allowed-tools: Bash, Read, Write, Edit, WebSearch, WebFetch
homepage: https://github.com/anyvm-org/anyvm
repository: https://github.com/anyvm-org/anyvm
author: neilpang
license: MIT
user-invocable: true
metadata:
  tags:
    - vm
    - qemu
    - freebsd
    - hardenedbsd
    - hyprbsd
    - opnsense
    - ghostbsd
    - midnightbsd
    - nextbsd
    - openbsd
    - netbsd
    - dragonflybsd
    - solaris
    - omnios
    - openindiana
    - tribblix
    - haiku
    - ubuntu
    - debian
    - rockylinux
    - almalinux
    - openeuler
    - alpine
    - loongarch64
    - powerpc
    - alpha
    - blissos
    - android
    - hurd
    - plan9
    - reactos
    - libernt
    - riscos
    - redox
    - bsd
    - illumos
    - linux
    - virtualization
---

# anyvm Skill

You are an expert at running and debugging BSD, Illumos, Linux, Android (BlissOS), GNU Hurd, Plan 9, ReactOS, and LiberNT virtual machines using **anyvm** — a single-file Python tool that bootstraps guest VMs with QEMU on Linux, macOS, and Windows. It downloads pre-built cloud images, sets up firmware, configures access (SSH, or telnet for Plan 9 and ReactOS), and boots the guest with sane defaults.

## When to Activate

Activate this skill when the user wants to:
- Start, stop, or manage a BSD/Illumos/Linux/Haiku/Android/Hurd/Plan 9 VM
- Debug issues inside a running VM (networking, packages, services)
- Run commands inside a VM via SSH
- Set up port forwarding, shared folders, or VNC access
- Troubleshoot QEMU or VM boot issues
- Build or test software across many OS / CPU-architecture combinations

## Supported Guest Operating Systems

Architecture columns: x86_64 / i386 / aarch64 / riscv64 / powerpc64 / sparc64 / s390x / loongarch64.

| Guest OS | x86_64 | i386 | aarch64 | riscv64 | ppc64 | sparc64 | s390x | loongarch64 |
|---|---|---|---|---|---|---|---|---|
| FreeBSD (10.4–15.1 on x86_64, 12.4–15.1 elsewhere, ppc64le 14.5/15.1; desktop: -xfce/-gnome/-kde6) | Yes | — | Yes | Yes | Yes | — | — | — |
| HardenedBSD (release `15` tracks the rolling 15-STABLE branch) | Yes | — | — | — | — | — | — | — |
| HyprBSD (release `15.1`; FreeBSD 15.1 + Hyprland desktop, UEFI boot) | Yes | — | — | — | — | — | — | — |
| OPNsense (26.7; FreeBSD-based firewall appliance) | Yes | — | — | — | — | — | — | — |
| OpenBSD (7.3–7.9, desktop: -xfce/-gnome/-kde6/-mate/-lxqt/-lumina/-enlightenment) | Yes | — | Yes | Yes | — | Yes | — | — |
| NetBSD (32-bit x86 needs `--arch i386`, 11.0 and 11.1 also run 32-bit `--arch powerpc`, 11.1 `--arch alpha`, see below) | Yes | Yes (10.2, 11.0 and 11.1) | Yes | Yes | — | Yes | — | — |
| DragonFlyBSD | Yes | — | — | — | — | — | — | — |
| MidnightBSD | Yes | — | — | — | — | — | — | — |
| GhostBSD (FreeBSD-based desktop: MATE default, -xfce, -gershwin) | Yes | — | — | — | — | — | — | — |
| NextBSD (launchd/Mach userland; one rolling `continuous` release) | Yes | — | — | — | — | — | — | — |
| Solaris | Yes | — | — | — | — | — | — | — |
| OmniOS | Yes | — | — | — | — | — | — | — |
| OpenIndiana | Yes | — | — | — | — | — | — | — |
| Tribblix | Yes | — | — | — | — | — | — | — |
| Haiku | Yes | — | — | — | — | — | — | — |
| Ubuntu (e.g. 24.04) | Yes | — | Yes | Yes | Yes | — | Yes | — |
| Debian (12 / 13; riscv64 on 13 only) | Yes | — | Yes | Yes | Yes | — | — | — |
| Rocky Linux (9 / 10; ppc64le on 10 only) | Yes | — | Yes | — | Yes | — | Yes | — |
| AlmaLinux (9 / 10; ppc64le on 10 only) | Yes | — | Yes | — | Yes | — | Yes | — |
| openEuler (22.03-LTS-SP4 / 24.03-LTS-SP4 / 25.09) | Yes | — | Yes | Yes (25.09 only) | — | — | — | Yes (24.03-LTS-SP4 only) |
| Alpine (3.23 / 3.24) | Yes | — | Yes | — | — | — | — | — |
| BlissOS (Android-x86; 14/15/16 = Android 11/12L/13) | Yes | — | — | — | — | — | — | — |
| GNU Hurd (Debian; 32-bit needs `--arch i386`) | Yes | Yes | — | — | — | — | — | — |
| Plan 9 (9front; telnet console + 9P sync, not SSH) | Yes | — | — | — | — | — | — | — |
| ReactOS (0.4.15 / 0.4.16; i386 only, arch defaults to it; telnet console + tar sync, not SSH) | — | Yes | — | — | — | — | — | — |
| LiberNT (nt10.0-043-2555; ReactOS fork; telnet console + tar sync, not SSH) | Yes | — | Yes | — | — | — | — | — |
| RISC OS (5.30; 32-bit armv7 only, arch defaults to it; telnet agent + tar sync, not SSH) | — | — | — | — | — | — | — | — |
| Redox OS (0.9.0; Rust microkernel; telnet agent + tar sync, not SSH) | Yes | — | — | — | — | — | — | — |

> RISC OS is 32-bit ARM (`armv7`), which is not a column here because it is
> the only guest that uses it; `--os riscos` resolves to it on its own.

> NetBSD 11.0 and 11.1 also ship 32-bit PowerPC (`--arch powerpc`, NetBSD/macppc
> on QEMU `mac99`), and 11.1 `--arch alpha` (QEMU `clipper`). Neither is a column:
> no other guest uses them, and `powerpc` is not `powerpc64`. Both run under
> TCG only (no `--require-accel`), console only, with 1 CPU; powerpc also
> gets at most 256 MB. anyvm fetches the OpenBIOS (powerpc) and
> the kernel (alpha) they boot from from the netbsd-builder release itself.
> Every `--sync` backend works.

> The `--os` value is one of: `freebsd`, `hardenedbsd`, `hyprbsd`, `opnsense`, `ghostbsd`, `midnightbsd`, `nextbsd`, `openbsd`, `netbsd`, `dragonflybsd`, `solaris`, `omnios`, `openindiana`, `tribblix`, `haiku`, `ubuntu`, `debian`, `rockylinux`, `almalinux`, `openeuler`, `alpine`, `blissos`, `hurd`, `plan9`, `reactos`, `libernt`, `riscos`, `redox`.

### Special guests (read before using)

- **Plan 9 (9front)** has **no SSH**. anyvm talks to it over a telnet console and syncs `-v` folders over **9P** automatically. Starting it drops you into an interactive telnet session (press `Ctrl-]` to detach and leave the VM running). The SSH aliases, `ssh <port>` reconnect, `-- cmd` (goes to ssh), and `--sync rsync/scp/sshfs/nfs` guidance below do **not** apply to `plan9`.
- **ReactOS** is a **tech preview** and has **no SSH**: the image carries a small telnet server the builder bakes in, and anyvm drives the guest over it (same transport as `plan9`). It is published for 32-bit x86 only, and it is the one guest whose `--arch` anyvm does not take from the host: `--os reactos` resolves to `i386` by itself (older anyvm builds needed `--arch i386` spelled out). It boots on any host — ~18 s with KVM, ~35 s under Windows WHPX, ~68 s under pure TCG — but only because anyvm skips `-rtc driftfix=slew` for it; with that option its HAL calibrates a stall factor of 0 and every delay loop runs 2^32 times, so the boot never ends. Folder sync is `--sync tar` (its default and only backend): a ustar stream over that same telnet channel, pushed in at boot and pulled back after the command, with Windows-style guest paths (`-v "$PWD:C:\work"`). The SSH aliases, `ssh <port>` reconnect, `-- cmd` over ssh, and `--sync rsync/scp/sshfs/nfs` guidance below do **not** apply to `reactos`.
- **LiberNT** is a **tech preview** fork of ReactOS (NT 10.0; upstream publishes Debug snapshot builds only) and has **no SSH**: the builder bakes in the same no-login telnet server, anyvm drives it the same way as `reactos`, and folder sync is `--sync tar` (its default and only backend) with Windows-style guest paths (`-v "$PWD:C:\work"`). It ships x86_64 and aarch64, and `--os libernt` resolves its single release (`nt10.0-043-2555`) by itself. x86_64 is capped at 3072 MB of RAM whatever `--mem` asks (its HAL bug-checks when a DMA buffer lands above 4 GB). On a Linux host with an AMD CPU running under Hyper-V (WSL2, Hyper-V or Azure VMs) anyvm runs x86_64 under TCG instead of KVM unless `--cpu-type` is given: KVM nested on Hyper-V's AMD-V can lose guest CR8 writes, and the Debug kernel bug-checks on the resulting IRQL mismatch. The SSH aliases, `ssh <port>` reconnect, `-- cmd` over ssh, and `--sync rsync/scp/sshfs/nfs` guidance below do **not** apply to `libernt`.
- **RISC OS** is a **tech preview** and has **no SSH**: the image carries a small telnet agent written in Python that riscos-builder bakes in, and anyvm drives the guest over it. It is 32-bit ARM only and, like `reactos`, does not take `--arch` from the host: `--os riscos` resolves to `armv7` by itself (note `arm` is an alias for `aarch64`, a different guest entirely). anyvm downloads a **patched QEMU** for it automatically on Linux x86_64 — no released QEMU boots RISC OS on a Raspberry Pi machine. The VNC desktop takes keyboard and mouse input (anyvm attaches `usb-kbd` and `usb-mouse`; older pins were look-only because of a bug in the patched QEMU, not RISC OS), and the guest can also be driven with `-- cmd`. Folder sync is `--sync tar` (its default and only backend) and guest paths are RISC OS paths (`-v "$PWD:\$.work"`, not `/work`).
- **Redox OS** has **no SSH**: Redox ships no remote-access server at all, so redox-builder bakes in its own telnet agent. That agent cannot be an ordinary program — the 0.9.0 kernel has no process-creation syscall, spawning lives in userspace — so it is a `no_std` binary linked against Redox's own runtime. anyvm drives the guest over that channel, the same transport as `plan9`, `reactos` and `riscos`. It is x86_64 only. Its bootloader always shows a video-mode menu with no timeout; anyvm presses Return over the QEMU monitor until the guest is up, so no interaction is needed. Folder sync is `--sync tar` (its default and only backend), with ordinary Unix guest paths (`-v "$PWD:/work"`). The SSH aliases, `ssh <port>` reconnect, `-- cmd` over ssh, and `--sync rsync/scp/sshfs/nfs` guidance below do **not** apply.
- **NextBSD** publishes no versioned releases: upstream refreshes a single rolling `continuous` tag, and each builder release freezes one snapshot of it, so `--release` is only ever `continuous`. Folder sync works with `rsync`, `scp`, `nfs` or `tar`, but **not `sshfs`**.
- **GNU Hurd (Debian)** runs x86_64 or 32-bit `--arch i386`. Folder sync works with `rsync`, `scp`, or `nfs`, but **not `sshfs`** (Hurd has no FUSE).
- **NetBSD** ships i386 images for 10.2, 11.0 and 11.1 with netbsd-builder v2.3.1. Select them with `--arch i386`. Folder sync supports `rsync`, `scp`, `sshfs`, `nfs` and `tar`, plus `sys-nfs` on Linux hosts.
- **BlissOS (Android)** supports `scp` sync only; anyvm defaults its `--sync` to `scp`. You get root SSH plus the Android home screen on the VNC Web UI.
- **OPNsense** is a FreeBSD-based firewall appliance (amd64 only). You get root SSH into a configured appliance; the VNC console shows OPNsense's numbered menu and the web GUI is on guest port 443 (forward it with `-p`). **The root shell is csh** -- Bourne-isms like `2>&1` in a `-- cmd` are syntax errors, wrap in `sh -c '...'`. Folder sync is `rsync`/`scp`/`nfs`/`tar`; **no sshfs** (OPNsense's package repository has no fusefs-sshfs). Durable configuration lives in `/conf/config.xml`, not rc files.
- **HardenedBSD** builds amd64 only and publishes no numbered releases: `--release 15` follows the rolling 15-STABLE branch (each builder release freezes one upstream `LATEST` build, the same model as NextBSD's `continuous`). Behaves like FreeBSD otherwise; all five sync backends work.
- **HyprBSD** is FreeBSD 15.1 with a preconfigured Hyprland desktop (amd64 only). The image boots through UEFI only, so anyvm always starts it with OVMF. `--release 15.1` is built from upstream's final 15.1 ISO (builder versions before 2.0.3 used 15.1-rc3 under the same name). The Hyprland desktop needs host 3D: on a Linux host whose QEMU has OpenGL support (`qemu-system-modules-opengl` on Ubuntu/Debian) and a `/dev/dri/renderD*` the user can open (usually the `render` group), anyvm automatically gives the guest `virtio-vga-gl` + an `egl-headless` display and the VNC console shows the Hyprland login (user `anyvm`, password `anyvm.org`; software rendering is enough, so WSL2 works). Otherwise (macOS, Windows, no render node, or an explicit `--vga`) it boots to a text login with SDDM off. Behaves like FreeBSD otherwise; HyprBSD's `pf` firewall is disabled and all five sync backends work.
- **Rocky Linux** is the RHEL-compatible enterprise distribution (releases `9` and `10`). `10` has all four architectures; `9` has x86_64, aarch64 and s390x -- upstream publishes no 9 ppc64le cloud image. **No sshfs**: `fuse-sshfs` is EPEL-only, so folder sync is `rsync`/`scp`/`nfs`/`tar`. SELinux runs enforcing; files you add to `/root/.ssh` from outside the guest need relabelling or sshd ignores them.
- **AlmaLinux** is the other RHEL-compatible enterprise distribution, same shape as Rocky (releases `9` and `10`; `10` has four architectures, `9` has x86_64/aarch64/s390x). **No sshfs** (`fuse-sshfs` is EPEL-only) and SELinux runs enforcing, exactly as on Rocky. There is no 9 `ppc64le` image even though upstream publishes one: under emulation its cloud-init crashes repeatably inside Python 3.9 and the guest never gets a network.
- **Alpine** release names are the branch (`3.23`, `3.24`) -- patch bumps update the image within the same release name, like Ubuntu's `24.04`. Both releases ship x86_64 and aarch64; rsync, sshfs and the NFS client are pre-installed, so all five sync backends work.
- **openEuler** release names follow upstream in full (`22.03-LTS-SP4`, `24.03-LTS-SP4`, `25.09`). The `riscv64` port (25.09 only) has **no sshfs package** — use `rsync`/`scp`/`nfs` there. The `loongarch64` guest (24.03-LTS-SP4 only) needs QEMU >= 9.2 for the bundled EDK2 LoongArch firmware; on Linux x86_64 hosts with an older QEMU (e.g. Ubuntu 24.04's 8.2), anyvm automatically downloads a pinned QEMU 10.2.3 from the openeuler-builder release assets — no manual setup.

## Host Support

Hardware acceleration (KVM on Linux, HVF on macOS, WHPX/Hyper-V on Windows) is applied automatically when available (WHPX is auto-enabled on Windows when present); everything else runs under TCG software emulation (slow).

| Host | x86_64 | aarch64 | riscv64 | s390x | ppc64 | sparc64 | loongarch64 |
|---|---|---|---|---|---|---|---|
| Linux x86_64 | Yes | Yes | Yes | Yes | Yes | Yes | Yes |
| Linux aarch64 (arm64) | — | Yes | — | — | — | — | — |
| Linux s390x (IBM Z) | — | — | — | Yes (KVM) | — | — | — |
| macOS Apple Silicon | Yes (TCG) | Yes (HVF) | — | — | — | — | — |
| Windows x86_64 native | Yes | — | — | — | — | — | — |
| Windows x86_64 WSL | Yes | Yes | Yes | Yes | Yes | Yes | Yes |

i386 guests (ReactOS and the 32-bit NetBSD and GNU Hurd images) follow the `x86_64` column for host support and hardware acceleration. They use `qemu-system-i386`, which ships in the same package as the x86_64 emulator. NetBSD's i386 images use the QEMU `pc` machine. On Windows, anyvm uses `qemu-system-x86_64.exe` because only that binary supports WHPX.

## Installation

> **Install anyvm with `pip`, `pipx`, Homebrew (macOS) or winget (Windows). Without them, `curl` the single Python file.**

```bash
# Check if anyvm is already there
which anyvm 2>/dev/null || ls anyvm.py 2>/dev/null

# If not found, install it. With Python, from PyPI:
pip install anyvm.py

# Debian/Ubuntu refuse that ("externally-managed-environment"): use pipx there
sudo apt-get install -y pipx
pipx install anyvm.py
pipx ensurepath   # first time only, then re-open the shell

# macOS, brings qemu and zstd with it
brew install anyvm-org/tap/anyvm

# Windows, needs no Python and brings QEMU with it
winget install anyvm-org.anyvm
```

After any of these the command is `anyvm`: run `anyvm --os freebsd` where the
examples below say `python3 anyvm.py --os freebsd`.

The QEMU installer that winget starts asks for administrator rights (UAC). In an
unattended run use `winget install anyvm-org.anyvm --skip-dependencies` and install
QEMU yourself (below).

Fall-back, the single file:

```bash
curl -fsSL https://github.com/anyvm-org/anyvm/releases/download/v0.8.0/anyvm.py -o anyvm.py
chmod +x anyvm.py
```

Check <https://github.com/anyvm-org/anyvm/releases> for the current tag before
copying that URL — the pin here goes stale, and an old copy is not obviously
old: it runs fine and just lacks whatever was fixed since.

Only QEMU and standard system tools are required as dependencies (no other pip packages).

### Install QEMU dependencies

Not needed when anyvm came from the Homebrew tap or from winget with its dependencies.

**Linux (Debian/Ubuntu):**
```bash
sudo apt-get --no-install-recommends -y install \
  zstd ovmf xz-utils qemu-utils ca-certificates \
  qemu-system-x86 qemu-system-arm qemu-efi-aarch64 \
  qemu-efi-riscv64 qemu-system-misc u-boot-qemu \
  $(apt-cache show qemu-system-riscv >/dev/null 2>&1 && echo qemu-system-riscv) \
  qemu-system-ppc qemu-system-s390x qemu-system-sparc \
  openssh-client
```
(Drop the non-x86 packages if you only need x86_64 guests.)

**macOS:**
```bash
brew install qemu
```

**Windows:**
```bash
# MSYS2
pacman.exe -S --noconfirm mingw-w64-ucrt-x86_64-qemu
# or Chocolatey (pinned: qemu 2026.12.5 stops on an SDL3 error dialog)
choco install qemu --version=2026.8.11
```

**Docker (zero local install):**
```bash
docker run --rm -it ghcr.io/anyvm-org/anyvm:latest --os freebsd
```

## Core Commands

### Start a VM

```bash
# Basic: start a FreeBSD VM (auto-downloads image, auto-configures SSH)
python3 anyvm.py --os freebsd

# Specify version and architecture
python3 anyvm.py --os freebsd --release 14.3 --arch aarch64
python3 anyvm.py --os freebsd --release 14.3 --arch riscv64
python3 anyvm.py --os freebsd --release 15.1 --arch ppc64le

# OpenBSD (incl. sparc64)
python3 anyvm.py --os openbsd --release 7.5 --arch aarch64
python3 anyvm.py --os openbsd --arch sparc64

# NetBSD on 32-bit x86
python3 anyvm.py --os netbsd --release 11.1 --arch i386      # also 10.2, 11.0

# NetBSD 11.0 and 11.1 on 32-bit PowerPC (macppc) and 11.1 on alpha (TCG, console only)
python3 anyvm.py --os netbsd --release 11.1 --arch powerpc
python3 anyvm.py --os netbsd --release 11.1 --arch alpha

# Ubuntu across architectures (powerpc64 / s390x as well)
python3 anyvm.py --os ubuntu
python3 anyvm.py --os ubuntu --release 24.04
python3 anyvm.py --os ubuntu --arch s390x
python3 anyvm.py --os ubuntu --arch powerpc64

# openEuler (release names follow upstream in full)
python3 anyvm.py --os openeuler                                  # auto-selects 25.09
python3 anyvm.py --os openeuler --release 24.03-LTS-SP4
python3 anyvm.py --os openeuler --release 24.03-LTS-SP4 --arch aarch64
python3 anyvm.py --os openeuler --release 25.09 --arch riscv64
python3 anyvm.py --os openeuler --release 24.03-LTS-SP4 --arch loongarch64

# Alpine (release = branch: 3.23 / 3.24, both x86_64 and aarch64)
python3 anyvm.py --os alpine
python3 anyvm.py --os alpine --release 3.24 --arch aarch64

# AlmaLinux (9 / 10; ppc64le on 10 only)
python3 anyvm.py --os almalinux
python3 anyvm.py --os almalinux --release 10 --arch ppc64le

# Rocky Linux (9 / 10; ppc64le on 10 only)
python3 anyvm.py --os rockylinux
python3 anyvm.py --os rockylinux --release 10 --arch aarch64
python3 anyvm.py --os rockylinux --release 10 --arch ppc64le
python3 anyvm.py --os rockylinux --release 9 --arch s390x

# Debian (12 = bookworm, 13 = trixie; riscv64 on 13 only)
python3 anyvm.py --os debian
python3 anyvm.py --os debian --release 13 --arch aarch64
python3 anyvm.py --os debian --release 13 --arch riscv64
python3 anyvm.py --os debian --release 13 --arch ppc64le

# HardenedBSD (amd64 only; release 15 tracks the rolling 15-STABLE branch)
python3 anyvm.py --os hardenedbsd

# HyprBSD (FreeBSD 15.1 + Hyprland; amd64 only, boots via UEFI/OVMF)
python3 anyvm.py --os hyprbsd

# OPNsense firewall appliance (amd64 only; web GUI on guest port 443)
python3 anyvm.py --os opnsense
python3 anyvm.py --os opnsense -p 8443:443

# Illumos family
python3 anyvm.py --os solaris
python3 anyvm.py --os omnios
python3 anyvm.py --os openindiana
python3 anyvm.py --os tribblix

# GhostBSD (FreeBSD-based desktop)
python3 anyvm.py --os ghostbsd

# BlissOS (Android-x86): root ssh + the Android desktop on the VNC console
python3 anyvm.py --os blissos                 # latest (16, Android 13)
python3 anyvm.py --os blissos --release 15    # Android 12L
python3 anyvm.py --os blissos --release 14    # Android 11

# NextBSD (launchd/Mach userland; one rolling snapshot, amd64 or arm64)
python3 anyvm.py --os nextbsd
python3 anyvm.py --os nextbsd --arch aarch64

# GNU Hurd (Debian; 64-bit or 32-bit i386)
python3 anyvm.py --os hurd
python3 anyvm.py --os hurd --arch i386

# Plan 9 (9front) — telnet console + 9P folder sync, NOT ssh (Ctrl-] to detach)
python3 anyvm.py --os plan9

# ReactOS — i386 only (auto), telnet console + tar folder sync, NOT ssh
python3 anyvm.py --os reactos

# LiberNT — ReactOS fork, x86_64 or aarch64, telnet console + tar folder sync, NOT ssh
python3 anyvm.py --os libernt
python3 anyvm.py --os libernt --arch aarch64

# RISC OS — armv7 only (auto), telnet agent + tar folder sync, NOT ssh
python3 anyvm.py --os riscos

# Redox OS — Rust microkernel, telnet agent + tar folder sync, NOT ssh
python3 anyvm.py --os redox

# Custom resources
python3 anyvm.py --os freebsd --mem 4096 --cpu 4

# Pin a CPU model (e.g. for emulated aarch64)
python3 anyvm.py --os openbsd --arch aarch64 --cpu-type cortex-a72
```

If `--release` is omitted, anyvm auto-selects an available release for that OS.
`--arch` accepts: `x86_64` (default = host), `aarch64`, `riscv64`, `sparc64`, `powerpc64`, `s390x`, `loongarch64` (plus `i386` for NetBSD, GNU Hurd and ReactOS, and `powerpc` and `alpha` for NetBSD). Spell out `--arch i386` for the NetBSD and GNU Hurd 32-bit images. Only the combinations marked Yes in the table above are built.

Resource defaults: `--mem` is 4096 MB when the host has more than 4 GB RAM (else 2048); `--cpu` is the host core count capped at 8 with hardware acceleration, or 2 under TCG. Pass explicit values to override. BlissOS is the one exception: it defaults to 6144 MB, the amount its own builder builds and verifies with, because Android under software rendering needs it.

### Desktop releases (graphical, view via VNC Web UI)

```bash
# FreeBSD desktops
python3 anyvm.py --os freebsd --release 15.0-xfce
python3 anyvm.py --os freebsd --release 15.0-gnome
python3 anyvm.py --os freebsd --release 15.0-kde6

# OpenBSD desktops
python3 anyvm.py --os openbsd --release 7.9-xfce
python3 anyvm.py --os openbsd --release 7.9-gnome
python3 anyvm.py --os openbsd --release 7.9-kde6
python3 anyvm.py --os openbsd --release 7.9-mate
python3 anyvm.py --os openbsd --release 7.9-lxqt
python3 anyvm.py --os openbsd --release 7.9-lumina
python3 anyvm.py --os openbsd --release 7.9-enlightenment

# GhostBSD desktops (MATE is the default)
python3 anyvm.py --os ghostbsd
python3 anyvm.py --os ghostbsd --release 26.1-xfce
python3 anyvm.py --os ghostbsd --release 26.1-gershwin

# BlissOS exposes the Android home screen itself over the VNC Web UI
python3 anyvm.py --os blissos
```

### Run commands inside VM

**Start a VM and run an initial command:**
```bash
# anyvm starts the VM, runs the command, but the VM keeps running in the background
python3 anyvm.py --os freebsd -- uname -a

# Or start without an initial command
python3 anyvm.py --os freebsd
```

**After the VM is running, always use SSH directly for all subsequent commands.**
anyvm writes an SSH config alias keyed by the SSH port (and by `--ssh-name` if set), so you can use any of these:
```bash
# By the port-number alias anyvm prints (e.g. it forwarded host port 2222)
ssh 2222 uname -a

# Or explicitly with the port
ssh -p 2222 -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null root@localhost uname -a
ssh -p 2222 -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null root@localhost "pkg install -y cmake && cmake --version"
```

> **Important:** The VM does NOT shut down after the initial command completes — it keeps running in the background. anyvm prints exactly how to reconnect (`ssh <name>`, `ssh <port>`, `ssh <ssh-name>`). Once a VM is started, always use `ssh` directly for any further commands. Do NOT call `python3 anyvm.py --os ... -- command` again — that would try to start a new VM instance. Use `--ssh-name <name>` to get a memorable alias.
>
> **Telnet-guest exception:** none of `plan9`, `reactos`, `libernt`, `riscos` or `redox` has SSH. anyvm drops you into an interactive telnet console; press `Ctrl-]` to detach and leave the VM running. Reconnect with `telnet` on the port anyvm printed rather than `ssh`.

### Networking

```bash
# Custom SSH port (default: auto-detected free port, NOT a fixed number)
python3 anyvm.py --os freebsd --ssh-port 2222

# Memorable SSH alias (lets you `ssh myvm` afterward)
python3 anyvm.py --os freebsd --ssh-name myvm

# Additional port forwards (host:guest)
python3 anyvm.py --os freebsd -p 8080:80 -p 3306:3306

# Explicit protocol
python3 anyvm.py --os freebsd -p tcp:8443:443
python3 anyvm.py --os freebsd -p udp:5353:53

# Pick a network card model
python3 anyvm.py --os freebsd --nc e1000

# Public access (bind mapped ports to 0.0.0.0)
python3 anyvm.py --os freebsd --public -p 8080:80
# Narrower variants:
python3 anyvm.py --os freebsd --public-ssh    # expose only SSH on 0.0.0.0
python3 anyvm.py --os freebsd --public-vnc    # expose only the VNC Web UI on 0.0.0.0

# Enable IPv6 (disabled by default in QEMU slirp)
python3 anyvm.py --os freebsd --enable-ipv6

# DNS servers for the guest instead of the host's DNS, given to it over DHCP
python3 anyvm.py --os freebsd --dns-server 1.1.1.1 --dns-server 8.8.8.8

# Tell the guest which host port its SSH back-channel should use (default 22)
python3 anyvm.py --os freebsd --host-ssh-port 2200

# Authorize the VM's public key on the host, which is what makes reverse SSH
# (guest -> host) work
python3 anyvm.py --os freebsd --accept-vm-ssh
```

### Shared Folders

```bash
# Share host directory into VM (repeatable)
python3 anyvm.py --os freebsd -v /home/user/project:/root/project

# Choose sync method
python3 anyvm.py --os freebsd -v /src:/root/src --sync sshfs
```

Sync modes (`--sync`): `rsync` (default), `sshfs`, `nfs`, `sys-nfs`, `scp`, `no`/`off` (disable).
- `nfs` runs anyvm's **bundled user-space NFS server** (anyvm-org/nfsd, v3/v4 + portmapper) on the host — no kernel nfsd, no root, and it works on Linux, macOS, and Windows hosts (`mynfs` is an accepted alias).
- On **Linux**, the v3-only guests (`openbsd`, `netbsd`, `dragonflybsd`) need portmapper port 111, which the system `rpcbind` usually owns — use `--sync sys-nfs` for them there. `sys-nfs` uses the host kernel NFS server (needs root/sudo; not available on macOS/Windows).
- `sshfs` needs FUSE in the guest and is **not supported on Windows hosts**; `rsync` needs `rsync.exe` on Windows.
- Guest-specific: **Plan 9** ignores `--sync` and shares `-v` folders over 9P automatically; **GNU Hurd** supports rsync/scp/nfs but not sshfs; **BlissOS** supports scp only (and defaults to it); **openEuler riscv64** has no sshfs package — use rsync/scp/nfs.

### Display and Console

```bash
# VNC Web UI is on by default (http://localhost:6080, auto-increments if busy)
python3 anyvm.py --os freebsd --release 15.0-kde6

# Custom resolution (default: 1280x800)
python3 anyvm.py --os freebsd --release 15.0-kde6 --res 1920x1080

# VNC with password (login username can be anything; password must match)
python3 anyvm.py --os freebsd --release 15.0-kde6 --vnc-password mypass

# Remote VNC tunnel (auto / cf / lhr / pinggy / serveo)
python3 anyvm.py --os freebsd --release 15.0-kde6 --remote-vnc cf

# Write the tunnel URL somewhere a script can read it (instead of the .remote file)
python3 anyvm.py --os freebsd --remote-vnc cf --remote-vnc-link-file /tmp/vnc.url

# Pick a VGA device (default virtio; std for NetBSD/Haiku; cirrus for OpenBSD amd64 desktops)
python3 anyvm.py --os netbsd --vga std

# Serial console on a host TCP port (auto from 7000 if no port given)
python3 anyvm.py --os freebsd --serial 7000

# QEMU monitor via telnet on localhost
python3 anyvm.py --os freebsd --mon 4444

# Disable VNC entirely
python3 anyvm.py --os freebsd --vnc off
```

### Run mode

```bash
# Foreground / console mode
python3 anyvm.py --os freebsd --console

# Background / detach (do not auto-enter an interactive SSH session)
python3 anyvm.py --os freebsd --detach
```

### Snapshot and local images

```bash
# Ephemeral VM — changes are NOT saved to disk
python3 anyvm.py --os freebsd --snapshot -- "pkg install -y nginx && nginx -v"

# Use a local qcow2 (skip downloading)
python3 anyvm.py --os freebsd --qcow2 ./output/freebsd/freebsd-14.3.qcow2

# Pin a specific builder version (selects matching cloud images)
python3 anyvm.py --os netbsd --builder 2.1.4
```

### Acceleration control

```bash
# Force pure software emulation (no KVM/HVF/WHPX) — slow but generic
python3 anyvm.py --os tribblix --tcg

# Windows: force WHPX (normally auto-enabled when available; use --tcg to opt out)
python3 anyvm.py --os freebsd --whpx

# Expose host PMU (perf/pmcstat/VTune); off by default to avoid #GP crashes
python3 anyvm.py --os ubuntu --enable-pmu -- perf stat ls
```

### Firmware and guest clock

```bash
# UEFI boot (implicit for FreeBSD)
python3 anyvm.py --os freebsd --uefi

# Point at a specific UEFI CODE firmware; implies --uefi and overrides the
# auto-detection, which looks next to the QEMU binary first (share/edk2/ovmf,
# share/OVMF, share/qemu) so a relocated install like ~/qemu-local works
python3 anyvm.py --os freebsd --firmware /path/to/OVMF_CODE.fd

# The matching VARS template, copied per-VM as the writable variable store.
# Auto-detected next to the CODE firmware when omitted.
python3 anyvm.py --os freebsd --firmware /path/OVMF_CODE.fd \
                 --firmware-vars /path/OVMF_VARS.fd

# NTP-sync the guest clock after boot. On by default for the DragonFlyBSD and
# Solaris families, off elsewhere; --sync-time off turns it back off.
python3 anyvm.py --os freebsd --sync-time
python3 anyvm.py --os solaris --sync-time off
```

## Debugging Guide

### VM won't start
1. Check QEMU is installed for the target arch: `qemu-system-x86_64 --version` (or `-aarch64`, `-riscv64`, `-s390x`, `-ppc64`, `-sparc64`, `-loongarch64`)
2. Check KVM is available: `ls /dev/kvm` (Linux)
3. Run with `--debug` for verbose output: `python3 anyvm.py --os freebsd --debug`
4. Check disk space — images are ~1-3GB each
5. If it boots but times out, raise the boot timeout: `--boot-timeout-sec 1800`
   (default is 600s; emulated/non-native arches and heavy guests like Solaris or DragonFlyBSD under TCG often need more)
6. If acceleration is flaky, force software emulation with `--tcg`

### SSH connection fails
1. Wait for the VM to fully boot (may take 30-60s, much longer under TCG)
2. Use the SSH port/alias shown in anyvm's output (it is auto-assigned, not a fixed 2222)
3. Try manually: `ssh -p <port> -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null root@localhost`
4. Inspect boot via serial console: `python3 anyvm.py --os freebsd --serial 7000` then `nc localhost 7000`
5. `plan9`, `reactos`, `libernt`, `riscos` and `redox` have no SSH — connect via telnet on the port anyvm printed instead

### Networking issues inside VM
1. SSH into the VM and check: `ifconfig` or `ip addr`
2. Test DNS: `ping -c1 google.com`
3. QEMU user-mode networking uses 10.0.2.0/24 — the gateway is 10.0.2.2
4. For IPv6 issues, ensure `--enable-ipv6` is set (off by default)
5. Try a different NIC model if the guest lacks a driver: `--nc e1000`

### Shared folder not syncing
1. Check sync mode compatibility with the guest OS (see the Shared Folders table above)
2. rsync is the most reliable default across BSD/Illumos/Linux
3. For `nfs`, remember the Linux port-111 caveat for v3-only guests — use `--sync sys-nfs` there
4. sshfs requires FUSE in the guest (no Hurd, no Windows host); try `--sync scp` as a fallback, or `--sync no` to disable

### VNC Web UI not loading
1. Check if port 6080 is already in use: `ss -tlnp | grep 6080`
2. anyvm auto-increments the web port if busy — check the terminal output (6081, 6082, ...)
3. Try a different VNC display: `--vnc 1` (port 5901)
4. For remote/headless hosts, use a tunnel: `--remote-vnc cf` (or `lhr`/`pinggy`/`serveo`)

### Performance issues
1. Increase memory: `--mem 4096` or `--mem 8192`
2. Increase CPUs: `--cpu 8` (default caps at 8 with acceleration, 2 under TCG)
3. Ensure KVM/HVF/WHPX acceleration is active (check `--debug` output for "accel" lines)
4. Use `--disktype virtio` (default; `ide` for DragonFlyBSD)
5. Non-native arches (e.g. aarch64/riscv64/s390x/ppc64/sparc64/loongarch64 on an x86 host) run under TCG and are inherently slow

## Key File Locations

- **Images**: `<data dir>/{os}/{os}-{version}.qcow2`
- **UEFI vars**: per-VM writable VARS file copied next to the image
- **SSH keys**: downloaded alongside images (`.key` files)
- **Data dir**: `--data-dir /path/to/storage` (`--workingdir` is an accepted
  alias). The default depends on how anyvm
  got there. Run from a downloaded/checked-out `anyvm.py` and it is
  `<that file's dir>/output`, as before. Installed by a packager (the pipx/pip
  console script, the Homebrew formula) it is a per-user cache instead:
  `%LOCALAPPDATA%\anyvm\images`, `~/Library/Caches/anyvm/images`, or
  `$XDG_CACHE_HOME/anyvm/images` (`~/.cache/anyvm/images`). An installed copy
  never writes multi-GB images into its own package directory, where the next
  upgrade would silently take them with it. The packaging sets `ANYVM_INSTALLED`
  (or calls the `main_installed` entry point) to say so — anyvm does not guess
  it from its own path, because that misreads a vendored copy or a checkout
  that happens to sit under a `site-packages` directory.
- **Cache dir**: `--cache-dir /path/to/cache` (avoids re-download/re-extract; pairs with `--snapshot`)

## Important Notes

- anyvm downloads pre-built images automatically on first run — internet access is required
- **Under WSL, point `--data-dir` at a Windows drive** (`/mnt/f/...`). WSL's
  `ext4.vhdx` only ever grows: a few images under `$HOME` or `~/.cache` inflate
  it by gigabytes permanently, and deleting them afterwards does not give the
  space back — that needs `wsl --shutdown` plus a manual compact
  (`wsl --manage <distro> --set-sparse true` on recent WSL). A `/mnt/<drive>`
  path is a pass-through mount and never touches the vhdx.
- Default SSH credentials use key-based auth (keys are bundled with images)
- The default SSH host port is an auto-detected free port, not a fixed 2222 — read anyvm's output
- The VNC Web UI is a built-in feature — no extra software needed
- Use `--snapshot` for disposable testing — it won't modify the base image
- On macOS Apple Silicon, x86_64 VMs run via QEMU TCG (slower, no KVM) while aarch64 VMs use HVF
- On nested AMD KVM hosts (e.g. KVM inside WSL2 / Hyper-V), anyvm automatically drops AVX512 from `-cpu host` (nested AMD-V corrupts AVX512 state and makes modern guests like Ubuntu 26.04+ randomly segfault); override with `--cpu-type` if needed
- All guest images are built by CI in companion repos (e.g., anyvm-org/freebsd-builder) and published as GitHub Releases
- Builder/release fetching honors `GITHUB_TOKEN` / `GH_TOKEN` if set (avoids API rate limits)
