<div align="center">

<img src="assets/banner.jpeg" alt="X Pilar v0.01 Banner" width="100%" />

<br /><br />

<img src="assets/logo.jpeg" alt="X Pilar Logo" width="72" />

# X Pilar v0.01

**Wifi & Bluetooth Update** · Device: **`X Origamly`**

![Status](https://img.shields.io/badge/release-v0.01%20beta-0b0f17?style=flat-square)
![Arch](https://img.shields.io/badge/arch-x86%2032--bit%20protected-0b0f17?style=flat-square)
![Memory](https://img.shields.io/badge/ram%20ceiling-8%20MB-0b0f17?style=flat-square)
![Filesystem](https://img.shields.io/badge/fs-PilarFS%20FNV--1a-0b0f17?style=flat-square)
![Distribution](https://img.shields.io/badge/distribution-origamlydev%20release-0b0f17?style=flat-square)

</div>

---

## System Requirements (`<= 8 MB RAM`)

| Component | Minimum Requirement | Recommended Requirement |
| :--- | :--- | :--- |
| **System RAM** | `8 MB` (`8,388,608` bytes) — strict upper ceiling | `8 MB` (`8,388,608` bytes) clean contiguous RAM |
| **Architecture** | `x86` 32-bit Protected Mode (`i686`) | `x86` 32-bit Protected Mode with PS/2 & PCI I/O |
| **Boot Media** | `xpilar.iso` (`536,576` bytes) via El Torito / Multiboot v1 | `xpilar.iso` via QEMU (`-m 8M`), VM, or bootable media |
| **Display & Input** | `80x25` VGA text mode (`0xB8000`) + PS/2 keyboard | `80x25` non-blinking VGA console + responsive PS/2 input |
| **Storage & Profiles** | In-memory `PilarFS` (`32` slots, `64 KB` max/file) | `PilarFS` + `net_profiles.cfg` with FNV-1a checksum checks |
| **Wireless & BT** | HAL mode (`wifi` / `bt` toggle & `net` workspace) | HAL mode + PCI wireless (`0x02`) / BT (`0x0D:0x11`) hardware |

---

## What's Included in `v0.01`

- **Device Identity**: Preconfigured around the **`X Origamly`** device profile across boot banners, system info, and connection views.
- **Wi-Fi & LAN Controls**: Radio state switching (`on`/`off`), bus/HAL probing, network slot selection (`1`–`4`), PSK entry for secured networks, and active link management (`wifi` and `net`).
- **Bluetooth & PIN Pairing**: Radio state switching (`on`/`off`), controller probing, PIN/passkey pairing (`bt pair <slot> <pin>` and `[P]`), and peer connect/disconnect (`[C]`).
- **Profile Persistence (`net_profiles.cfg`)**: Save and reload wireless/Bluetooth state inside `PilarFS` with 32-bit FNV-1a integrity verification (`verify net_profiles.cfg`).
- **Integrity & Diagnostics**: Embedded FNV-1a image seal verification (`0xAE8C316D` over `77,114` bytes), read-only file locks (`lock`/`unlock`), 32-entry `audit` ring, and `0xSSFFFCCCC` `XP_STATUS` decoding.

---

## Memory & Integrity Layout

| Parameter | Value |
| :--- | :--- |
| **RAM Ceiling** | `0x00800000` (`8,388,608` bytes / `8,192` KB) |
| **Kernel Load Base** | `0x00100000` (Multiboot v1 + El Torito ISO boot) |
| **Kernel Image Seal** | `[0x00100000..0x00112D3A)` (`77,114` bytes · FNV-1a `0xAE8C316D`) |
| **PilarFS Arena** | `0x00400000`–`0x007FFFFF` (`4,194,304` bytes · 32 static slots, 64 KB max/file) |
| **Console Mode** | 80x25 VGA text (`0xB8000`), non-blinking attributes (`bit 7 == 0`) |

---

## Connection Workspace (`net` / `connect`)

Launch from the `pilar>` prompt using `net` or `connect`:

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

### Verified Image

- **ISO**: `xpilar.iso` (`536,576` bytes)
- **SHA-256 (`xpilar.iso`)**: `0b661836afde4091f8bceefd0f31f15c92dbd743a0f4d7801e03acd319d0bd73`

### Boot in QEMU (`8 MB` Ceiling)

```sh
qemu-system-i386 -cdrom xpilar.iso -m 8M
