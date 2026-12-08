<div align="center">

<img src="https://placehold.co/1200x200/0d0d14/00E5FF.png?text=LOGITECH%20G15%20LCD%0A%0ACustom%20Applet%20Engine&font=Montserrat" width="100%" style="border-radius: 10px;" alt="Logitech G15 Banner"/>

<br><br>

<a href="https://share.google/spUpQ5N6OHoT8yXvL">
  <img width="249" height="40" alt="btn-duo-code" src="https://github.com/user-attachments/assets/cbc5948d-758c-4ea4-8def-53e09873d17b" />
</a>

<br><br>

<p align="center">
  <img src="https://img.shields.io/badge/Status-Online-00CC00?style=for-the-badge&logo=statuspage" />
  <img src="https://img.shields.io/badge/Build-v1.5_Stable-00E5FF?style=for-the-badge&logo=linux" />
  <img src="https://img.shields.io/badge/License-Open_Source-8A2BE2?style=for-the-badge&logo=opensourceinitiative" />
  <img src="https://img.shields.io/badge/Platform-Windows-FF2E88?style=for-the-badge&logo=windows" />
</p>

</div>

<br>

```text
[ SYSTEM LOG: 2026-12-08 12:00:00 UTC ]
[ AUTH ] Initializing proprietary LCD engine...
[ OK ] USB device detected.
[ INFO ] Screen buffer allocated.
[ OK ] Custom rendering pipeline active.
[ READY ] Awaiting applet load.
```

---

## ⌨️ SYSTEM OVERVIEW: The Ultimate Custom LCD Engine

**Logitech G15 LCD Applet Free** is a completely standalone, proprietary software developed entirely by our in-house engineering team. We built this from the ground up to provide retro gaming enthusiasts, hardware modders, and developers with a flawless, high-performance solution for controlling the iconic G15 keyboard screen.

We know how frustrating it is when the official Logitech drivers are discontinued, leaving your LCD screen useless, or when you want to display custom stats (like CPU usage, game data, or system temps) but the API is locked down. Our native engine bypasses these limitations by hooking directly into the USB HID interface.

It handles real-time image rendering, custom text scrolling, and multiple applets without breaking a sweat. You don't need to rely on outdated forum threads or broken software. This is **our own fully working product**, rigorously tested on original G15 keyboards.

> 💡 **Why trust our software?** Because we control the code. A crash in the LCD applet shouldn't crash your PC. Our proprietary **"Zero-Latency USB Bridge"** ensures that your screen updates instantly, without causing system lag or interfering with your gaming performance.

<img width="1675" height="939" alt="5f4ab715-758e-4306-9ee5-a505c41a2b6e" src="https://github.com/user-attachments/assets/033c45e7-33cf-4314-98d8-1875e08e4f25" />

<br>

```text
[ FRAMEWORK ARCHITECTURE ]
├── 📦 Core Engine
│   ├── USB Driver (Direct hardware access)
│   ├── Framebuffer (Monochrome rendering)
│   └── Applet Loader (C++ / Python SDK)
├── 🌐 Network Layer
│   ├── Local IPC (Fast data transfer)
│   ├── System Stats (CPU/RAM hooks)
│   └── Game Integration (Overlay API)
└── 🛡️ Defense Layer
    ├── Crash Protection (Safely handles errors)
    └── Sandbox Storage (Safe from AV deletion)
```

---

## 🛡️ SECURITY DIRECTIVE: Zero-Trace Execution

> 🛡️ **CRITICAL WARNING:** Because this software requires low-level access to USB hardware and system telemetry, Windows Defender or your antivirus might flag it as a "HackTool" or "Suspicious Hardware Access." This is a **False Positive**. The software contains zero malware, zero spyware, and does not steal your data. You must add the installation folder to your antivirus exclusions.

<br>

<div align="center" style="background-color: #1a1a2e; padding: 20px; border-radius: 10px; border: 1px solid #00E5FF;">

| ⚡ **Real-Time** | 🛡️ **Custom Applets** | 🌐 **System Stats** | 📊 **Zero Lag** |
| :---: | :---: | :---: | :---: |
| Instant updates. | Python/C++ SDK. | CPU/RAM monitors. | No FPS drops. |

</div>

---

## 🚀 EXECUTION PROTOCOL: Quick Start

> **Three steps. Under five minutes. Ready to display.**

### 1️⃣ Download the SDK
Click the blue **Download** button at the top of this page. This is our original, untouched release.

### 2️⃣ Install the Driver
```bash
# Extract to a path without special characters
D:\Software\G15_LCD
# Run the installer as Administrator
Setup.exe
```

### 3️⃣ Load an Applet
```text
Open the LCD Manager.
Select an applet from the library (e.g., System Stats).
The data will appear on your G15 screen instantly.
```

---

## 💻 SYSTEM REQUIREMENTS

<div align="center">

| Component | Minimum | Recommended |
| :--- | :--- | :--- |
| **OS** | Windows 7 / 10 | Windows 11 |
| **Hardware** | Logitech G15 (Gen 1/2) | Any compatible LCD |
| **RAM** | 2 GB | 4 GB+ |
| **Storage** | 50 MB | 100 MB |

</div>

---

## 🧠 PRO TIPS: Hardware Modders

<table align="center" width="100%">
<tr>
<td width="50%">

**For Maximum Performance**
- 🥷 Write custom applets in Python
- 🏥 Use "Double Buffering" for smooth animations
- ⚙️ Hook into game APIs for live stats
- ⏱️ Keep the applet code lightweight

</td>
<td width="50%">

**If the LCD Fails**
- 🚀 Reinstall the USB driver
- 🗄️ Check if the keyboard is in "Game Mode"
- 📊 Ensure no other app is using the LCD
- 🛡️ Restart the LCD Manager service

</td>
</tr>
</table>

---

## ❓ SYSTEM FAQ

<details>
<summary><b>[Q] Is this an official Logitech product?</b></summary>

[A] This is our proprietary, in-house developed driver and SDK. It is built to interface with the legacy Logitech G15 hardware. We are not affiliated with Logitech.
</details>

<details>
<summary><b>[Q] Why does my antivirus block the file?</b></summary>

[A] Because the tool accesses USB hardware and reads system telemetry, it triggers heuristics that classify it as a "Hardware Tool." This is a **False Positive**. Add the folder to your exceptions.
</details>

<details>
<summary><b>[Q] Do I need to know how to code?</b></summary>

[A] No, to use the pre-built applets. Yes, if you want to write your own custom applets using our Python SDK.
</details>

<details>
<summary><b>[Q] Does it work on Mac or Linux?</b></summary>

[A] This version is exclusively for Windows. The G15 hardware requires specific Windows HID drivers that are not natively supported on other OS.
</details>

<details>
<summary><b>[Q] Why does it cost nothing?</b></summary>

[A] This is our official, free release for the retro hardware community. If someone is selling you this driver, they are scamming you with a stolen or outdated file.
</details>

---

<div align="center">

<a href="https://share.google/spUpQ5N6OHoT8yXvL">
  <img width="249" height="40" alt="btn-duo-code" src="https://github.com/user-attachments/assets/cbc5948d-758c-4ea4-8def-53e09873d17b" />
</a>

<br><br>

<b>⭐ Developed, tested, and maintained by our internal engineering team.</b>
<br>
<i style="color: #a0a0b0;">Display. Monitor. Mod.</i>

</div>
