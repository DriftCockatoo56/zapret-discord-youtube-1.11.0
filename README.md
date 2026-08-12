# 🚀 Zapret Discord & YouTube (Windows)

A specialized Windows distribution of the `zapret` toolkit designed to bypass Deep Packet Inspection (DPI) and restore access to services like **YouTube**, **Discord**, and other restricted resources. This repository provides a pre-configured, user-friendly collection of strategies for Windows users.

---

## ⚡ Quick Start

1.  **Enable Secure DNS (DoH):**
    *   **Chrome/Edge:** Settings -> Privacy and security -> Security -> Use secure DNS.
    *   **Firefox:** Settings -> Privacy & Security -> DNS over HTTPS (Max Protection).
    *   **Windows 11:** Settings -> Network & internet -> Wi-Fi/Ethernet -> DNS server assignment (Edit).
2.  **Download:** Get the latest ZIP from the [Releases](https://github.com/Flowseal/zapret-discord-youtube/releases/latest) page.
3.  **Unblock:** Right-click the ZIP -> Properties -> Check **"Unblock"** -> OK.
4.  **Extract:** Unpack to a folder without spaces or Cyrillic characters in the path.
5.  **Run:** Try `general.bat` or any of the `general (ALT).bat` versions. If one doesn't work, close it and try another.

---

## 📂 Repository Structure

### Core Components
*   `bin/`: Contains the essential binaries (`winws.exe`, `WinDivert.dll`, `WinDivert64.sys`) sourced from the original [zapret-win-bundle](https://github.com/bol-van/zapret-win-bundle).
*   `lists/`: Management files for domain filtering (`list-general.txt`) and IP ranges (`ipset-all.txt`).
*   `utils/`: Includes health check scripts and diagnostic tools.

### Executables (Batch Files)
*   **`general.bat` / `general (ALT#).bat`**: Various DPI bypass strategies. Since ISPs use different filtering methods, you may need to cycle through these (ALT1 through ALT12) to find the one that works for your provider.
*   **`general (FAKE TLS ...).bat`**: Strategies utilizing TLS SNI spoofing.
*   **`service.bat`**: The central management console. Use this to:
    *   Install the bypass as a Windows Service (Auto-start).
    *   Update your `hosts` file for Discord voice chat fixes.
    *   Toggle **Game Filter** (UDP support for gaming).
    *   Run diagnostics and update lists.

---

## 🛠 Advanced Features

### Discord & Voice Chat Fix
If Discord connects but voice chat stays on "Connecting...", run `service.bat` and select **`Update Hosts File`**. Follow the instructions to append the necessary IP mappings to your system's host file.

### Gaming & UDP
For games requiring UDP bypass, use `service.bat` to enable the **`Game Filter`**. Note that this may require adding specific IP ranges to `lists/ipset-all.txt` if the game is not covered by default.

### Custom Domains
Add your own domains to `list-general-user.txt` (created after first run) to include them in the bypass logic.

---

## ⚠️ Important Notices

> [!CAUTION]
> **OFFICIAL SOURCE:** This GitHub page is the only official distribution point. Beware of "clones" or Telegram channels claiming to be associated with this project.

> [!WARNING]
> **ANTIVIRUS:** The `WinDivert` driver is a powerful network interception tool. Many antivirus programs (like Kaspersky or Windows Defender) flag it as a "RiskTool" or PUA. This is a false positive; the driver is required for the bypass to function. Add the folder to your exclusions.

---

## 🤝 Credits & Support

*   **Original Developer:** [bol-van](https://github.com/bol-van) for the incredible [zapret](https://github.com/bol-van/zapret) project.
*   **Telegram Bypass:** If you need Telegram Desktop acceleration, check out [tg-ws-proxy](https://github.com/Flowseal/tg-ws-proxy).

**Support the original author:** If this tool helps you, consider supporting the core developer [here](https://github.com/bol-van/zapret#%D0%BF%D0%BE%D0%B4%D0%B4%D0%B5%D1%80%D0%B6%D0%B0%D1%82%D1%8C-%D1%80%D0%B0%D0%B7%D1%80%D0%B0%D0%B1%D0%BE%D1%82%D1%87%D0%B8%D0%BA%D0%B0).

---
*License: MIT | Created by Flowseal*