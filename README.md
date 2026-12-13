<div align="center">

<img src="assets/logo.jpeg" alt="X Pilar Logo" width="72" />

# X Pilar v0.01

**Wifi & Bluetooth Update** · Device: **`X Origamly`**

![Status](https://img.shields.io/badge/release-v0.01%20beta-0b0f17?style=flat-square)
![Arch](https://img.shields.io/badge/arch-x86%2032--bit%20protected-0b0f17?style=flat-square)
![Memory](https://img.shields.io/badge/ram-8%20MB%20ceiling-0b0f17?style=flat-square)
![Filesystem](https://img.shields.io/badge/fs-PilarFS%20FNV--1a-0b0f17?style=flat-square)
![Distribution](https://img.shields.io/badge/distribution-origamlydev%20release-0b0f17?style=flat-square)

<br />

<a href="https://github.com/origamlydev/X-Pilar/releases/tag/v0.01">
  <img src="https://img.shields.io/badge/Download-xpilar.iso%20(v0.01)-0b0f17?style=for-the-badge" alt="Download X Pilar v0.01" />
</a>

</div>

---

## System Requirements

| Component | Minimum Requirement | Recommended Requirement |
| :--- | :--- | :--- |
| **System RAM** | `8 MB` (`8,388,608` bytes) ceiling | `8 MB` (`8,388,608` bytes) clean contiguous RAM |
| **Architecture** | `x86` 32-bit Protected Mode (`i686`) | `x86` 32-bit Protected Mode with PS/2 & PCI I/O |
| **Boot Media** | `xpilar.iso` (`536,576` bytes) | `xpilar.iso` via QEMU (`-m 8M`), VM, or boot media |
| **Display & Input** | `80x25` VGA text console + PS/2 keyboard | `80x25` non-blinking VGA console + PS/2 input |
| **Storage & Profiles** | In-memory `PilarFS` (`32` slots, `64 KB` max/file) | `PilarFS` + `net_profiles.cfg` with FNV-1a checks |
| **Wireless & BT** | HAL mode (`wifi`, `bt`, `net` workspace) | HAL mode + PCI wireless (`0x02`) / BT (`0x0D:0x11`) |

<br />

<div align="center">
  <img src="assets/banner.jpeg" alt="X Pilar v0.01 Banner" width="100%" />
</div>

---

## What's Included in `v0.01`

- **Device Identity**: Configured around **`X Origamly`** across system output and connection views.
- **Wi-Fi & LAN Controls**: Toggle radio state, scan bus/HAL availability, choose slots (`1`–`4`), enter PSK when required, and manage active links via `wifi` and `net`.
- **Bluetooth & PIN Pairing**: Toggle radio state, probe controller availability, pair targets with PIN/passkey (`bt pair <slot> <pin>` and `[P]`), and connect/disconnect peers (`[C]`).
- **Profile Persistence (`net_profiles.cfg`)**: Save and reload wireless/Bluetooth state inside `PilarFS` with 32-bit FNV-1a verification (`verify net_profiles.cfg`).
- **Integrity & Diagnostics**: Embedded FNV-1a image seal verification (`0xAE8C316D` over `77,114` bytes), read-only locks (`lock`/`unlock`), 32-entry `audit` ring, and `0xSSFFFCCCC` `XP_STATUS` codes.

---

## Memory & Integrity Layout

| Parameter | Value |
| :--- | :--- |
| **RAM Ceiling** | `0x00800000` (`8,388,608` bytes / `8,192` KB) |
| **Kernel Load Base** | `0x00100000` (Multiboot v1 + El Torito ISO boot) |
| **Kernel Image Seal** | `[0x00100000..0x00112D3A)` (`77,114` bytes · FNV-1a `0xAE8C316D`) |
| **PilarFS Arena** | `0x00400000`–`0x007FFFFF` (`4,194,304` bytes · 32 slots, 64 KB max/file) |
| **Console Mode** | 80x25 VGA text (`0xB8000`), non-blinking attributes (`bit 7 == 0`) |

---

## Support & HAL Matrix

| Subsystem | Behavior in `v0.01` | Session / Scope Detail |
| :--- | :--- | :--- |
| **Core & Console** | Active | 80x25 non-blinking text shell (`pilar>`) within the 8 MB ceiling |
| **PilarFS & Seals** | Active | In-memory file slots, FNV-1a checks, and `lock`/`unlock` (resets on power loss) |
| **Wi-Fi / LAN / BT** | HAL Control & Probing | State toggle, slot/PIN pairing, and `net_profiles.cfg` without full TCP/IP or BT host stacks |

---

## Connection Workspace (`net` / `connect`)

Open from `pilar>` using `net` or `connect`:

| Key | Action |
| :--- | :--- |
| `W` | Toggle Wi-Fi |
| `B` | Toggle Bluetooth |
| `S` | Probe wireless & Bluetooth hardware |
| `1`–`4` | Select network or Bluetooth entry |
| `P` | Pair Bluetooth device with a PIN/passkey |
| `C` | Connect or disconnect selected link/peer |
| `V` | Save profile to `PilarFS` (`net_profiles.cfg`) |
| `L` | Load profile from `PilarFS` (`net_profiles.cfg`) |
| `Q` / `ESC` | Return to `pilar>` prompt |

---

## Available Commands

| Subsystem | Commands |
| :--- | :--- |
| **System** | `help`, `info`, `mem`, `pci`, `audit`, `setting`, `clear`, `echo` |
| **Storage & Checksum** | `ls`, `cat`, `write`, `verify`, `lock`, `unlock`, `rm`, `hexdump`, `wc` |
| **Wireless & Bluetooth** | `net`, `connect`, `wifi`, `bt` |
| **Execution & Power** | `history`, `run`, `err`, `laststatus`, `reboot`, `shutdown` |

---

## Release Artifact & Usage

### Verified Binary Release

- **ISO**: `xpilar.iso` (`536,576` bytes)
- **SHA-256 (`xpilar.iso`)**: `0b661836afde4091f8bceefd0f31f15c92dbd743a0f4d7801e03acd319d0bd73`
- **Release Page**: [X Pilar v0.01 Release](https://github.com/origamlydev/X-Pilar/releases/tag/v0.01)

### Verify Checksum & Boot

Linux / macOS:

    echo "0b661836afde4091f8bceefd0f31f15c92dbd743a0f4d7801e03acd319d0bd73  xpilar.iso" | sha256sum -c -
    qemu-system-i386 -cdrom xpilar.iso -m 8M

Windows (PowerShell):

    (Get-FileHash .\xpilar.iso -Algorithm SHA256).Hash.ToLower()
    qemu-system-i386 -cdrom xpilar.iso -m 8M

---

## Release History

- **`v0.01`** — Wifi & Bluetooth update for **`X Origamly`**: added Wi-Fi/LAN and Bluetooth HAL controls, PIN pairing, `net_profiles.cfg` persistence, FNV-1a verification, and the interactive `net` / `connect` screen.

---

## Rights & Distribution Notice

- **X Pilar** and **X Origamly** are distributed as controlled release artifacts by **origamlydev** under the **Origamly** ecosystem; proprietary source code is not distributed for open modification or redistribution.
- Do not alter, repackage, or redistribute release artifacts as modified builds under the **X Pilar** or **origamlydev** name without explicit permission.

**origamlydev** · Origamly Ecosystem
