# SAM-Android16_FRP

![Android 16 Security Research](https://img.shields.io/badge/Target-Android%2016-green)


Automated Factory Reset Protection (FRP) bypass for Android 16 using AT-command shell injection via the modem interface.

---

## 📖 Overview

This repository contains a professional exploit sequence designed to bypass security protections on Android 16. It leverages a vulnerability in the modem's `AT+CAMEAUTO` command to inject shell scripts, elevate privileges to **UID 1000 (System)**, and force-enable ADB with auto-confirmation.

### Key Features
* **Zero-User Interaction:** Automatically authorizes USB debugging.
* **Low-Level Injection:** Operates via Serial/UART modem ports.
* **Payload Management:** Handles fragmented Base64 delivery to bypass buffer limits.

---

## 🛠 Technical Workflow

The bypass occurs in three main phases:

1.  **Environment Preparation**: Unlocks the modem debug mode and sets persistent system properties to enable ADB.
2.  **Binary Reconstruction**: Streams a gzipped APK in four chunks to the device's `/data/log/` directory.
3.  **Exploit Execution**: Installs the APK via the `PrePackageInstaller` (bypassing SDK version checks) and triggers a system-wide broadcast to enable USB debugging.


## Disclaimer
Educational and Research Use Only. This tool is intended for security researchers and authorized forensic professionals. Unauthorized access to a mobile device is a violation of local and international laws. The developers assume no liability for misuse or damage to hardware.
