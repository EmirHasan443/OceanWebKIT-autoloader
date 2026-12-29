# 🌊 OceanBoxKIT Autoloader

An offline homescreen autoloader installer for PS5 firmware **14.00 – 14.42**, customized with the **OceanBox** visual theme and branding.

**OceanBoxKIT** packages the WebKit + kernel exploit chain directly inside a self-contained installer ELF, caches it locally via PS5 AppCache, and creates a dedicated homescreen shortcut (**OceanBoxKIT autoloader**) that runs completely offline—**no PC, DNS, or external web server required** after initial setup.

---

## ✨ Features

- **PS5 Firmware 14.00 – 14.42 Support**: Bundled offsets and calibrations for **14.00, 14.10, 14.20, 14.22, 14.23, 14.40, and 14.42**.
- **100% Offline Homescreen Launch**: Runs directly from the console's local AppCache once installed.
- **OceanBox Visual Experience**: Custom light-blue and white OceanBox interface across the installer, pointer, and exploit screens.
- **Built-in ELF Loader & Automatic Handoff**: Initializes `elfldr` on `127.0.0.1:9021` and automatically launches the bundled unified autoloader (`/data/elnino_autoloader/autoload.elf`).
- **Custom Payload Automation (`autoload.txt`)**: Automatically loads your listed payloads from USB (`/mnt/usb0`–`/mnt/usb7/ps5_autoloader/autoload.txt`) or internal storage (`/data/ps5_autoloader/autoload.txt`), or launches **Payload Manager** if no list is found.
- **Isolated App Identity**: Uses dedicated Title ID **`OBOX00001`** on port `18183` to prevent conflicts with other homescreen loaders.

---

## 🚀 Installation & Activation (PS5)

> **Prerequisite:** Your PS5 must be on firmware **14.00 – 14.42** and **already have an active jailbreak** capable of sending ELF files (via `elfldr` or Payload Manager).

1. Download the latest **`OceanBoxKIT.elf`** from the **Releases** tab of this repository.
2. Send **`OceanBoxKIT.elf`** to your PS5 using your existing ELF loader or Payload Manager.
3. The PS5 browser will open automatically and cache the offline files. Wait until the progress bar reaches **100%** and displays the installation confirmation.
4. **Reboot** your PS5 once.
5. Launch **OceanBoxKIT autoloader** directly from your PS5 homescreen. The exploit chain will execute automatically and hand off to your payloads or Payload Manager.

*(Note: If an exploit attempt fails, fully power off the PS5 rather than using Rest Mode or Restart before trying again.)*

## ⬇️ Download

* **Latest Release Page:** [OceanBoxKIT Autoloader v1.0.8](https://github.com/EmirHasan443/OceanWebKIT-autoloader/releases/tag/oceanboxkit-v1.0.8)
* **Direct Installer ELF:** [`OceanBoxKIT.elf`](https://github.com)

## 🎯 Supported System Firmwares

**OceanBoxKIT Autoloader** includes full offset and calibration support for the following PS5 system software versions:

| Firmware Version | Status |
| :--- | :--- |
| **PS5 Firmware 14.42** | ✅ Ready & Supported |
| **PS5 Firmware 14.40** | ✅ Ready & Supported |
| **PS5 Firmware 14.23** | ✅ Ready & Supported |
| **PS5 Firmware 14.22** | ✅ Ready & Supported |
| **PS5 Firmware 14.20** | ✅ Ready & Supported |
| **PS5 Firmware 14.10** | ✅ Ready & Supported |
| **PS5 Firmware 14.00** | ✅ Ready & Supported |

---

## 🧰 Verified Payloads (`payloads-elf_14.00-14.42`)

The **`payloads-elf_14.00-14.42`** directory contains a curated collection of tested and verified ELF payloads confirmed to work reliably across **PS5 firmwares 14.00 – 14.42**:

* **`AniketosHEN.elf`**: A customized build derived from **onionHEN**, tested and verified to support **cheat files** properly on 14.00–14.42.
* **`nexHEN-PS5-1.50.elf`**: Homebrew enabler payload supporting fPKG execution and debug features on PS5 firmwares 14.00–14.42.
* **`kstuff.elf`**: Kernel patches enabling PS4/PS5 fPKG and homebrew execution.
* **`ShadowMountPlus_1.7beta13b.elf`**: Game mounting utility for external and internal titles.
* **`pldmgr_v0.6.7.elf`**: Standalone **Payload Manager v0.6.7** for managing and launching ELF payloads via web interface.
* **`web-file-mgr-v1.18.elf`**: Web-based file manager for browsing, managing, and transferring PS5 internal and USB files directly from a browser.

---

## 🌐 Online Browser Version

If you prefer running the exploit directly through the PS5 web browser using DNS without installing a homescreen app, check out the companion online host repository:

- **OceanBox-HEN (Online Host)**: `EmirHasan443/OceanBox-HEN`

---

## 📦 Automated Payloads (`autoload.txt`)

To auto-load payloads (such as `kstuff`, `etaHEN`, or FTP) right after the jailbreak succeeds:

1. Create a folder named `ps5_autoloader` on the root of a USB drive or inside `/data/` on your PS5.
2. Create a text file named `autoload.txt` inside that folder and list your payload filenames (one per line):
   ```text
   kstuff.elf
   !1000
   ftpsrv.elf
   ```
   - Use `!<ms>` (e.g., `!1000`) to add a delay in milliseconds between payloads.
   - If no `autoload.txt` file is detected, the embedded **Payload Manager** opens automatically.

---

## 🤝 Credits & Acknowledgments

- **OceanBox Repack (`@amirhasan443`)**: OceanBoxKIT UI redesign, branding, and packaging.
- **BreadJS, Ascend & GK1899**: Original ElNino WebKit & kernel exploit chain.
- **eymenhuda**: ElNino speed/timing optimizations and offline autoloader integration.
- **itsPLK**: `ps5-webkit-autoloader`, `ps5-unified-autoloader`, and `ps5-elfldr`.
- **sidharthify, n13ldo, ufm42, soniciso1 & john-tornblom**: Firmware offsets, SDK, and upstream loader contributions.

---

## 📄 License

Licensed under **GPL-3.0** — see `LICENSE` and `THIRD_PARTY_NOTICES.md` for details.
