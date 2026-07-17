# Asus ROG GL552VX Hackintosh macOS Tahoe

OpenCore EFI configuration for running macOS Tahoe (macOS 26) on the **ASUS ROG GL552VX** laptop. This EFI is optimized for hardware compatibility, featuring a successful Kaby Lake graphics spoof to run the latest macOS smoothly with full hardware acceleration and working external HDMI display output.

> [!WARNING]  
> This EFI configuration is created using OpenCore. Make sure to backup all your data before testing. I am not responsible for any hardware issues or data loss.

**Important Note:** Make sure to generate a unique SMBIOS for your machine before using this EFI. For more details, please refer to the [Dortania PlatformInfo Guide](https://dortania.github.io/OpenCore-Install-Guide/config.plist/skylake.html#platforminfo).

---

## Specifications (Specs)

| Component | Details |
| :--- | :--- |
| **Model** | ASUS ROG GL552VX |
| **CPU** | Intel Skylake Core i5-6300HQ (4 cores, 4 threads, 2.3 GHz - Turbo 3.2 GHz) |
| **iGPU** | Intel HD Graphics 530 (Spoofed as Kaby Lake HD 630 - 1536MB VRAM) |
| **dGPU** | Nvidia GeForce GTX 950M (Disabled completely via SSDT & boot-arg for battery life) |
| **Memory (RAM)** | 8 GB |
| **Internal Screen** | 15.6 inch, 1366 x 768 px resolution |
| **External HDMI** | Supported high-resolution output (tested up to 2K @ 60Hz) |
| **Wifi / Bluetooth** | Intel Wireless (Working via `itlwm.kext` and `IntelBluetoothFirmware.kext`) |
| **Ethernet** | Realtek RTL8111 Gigabit Ethernet |

---

## Status (What works & What doesn't)

###  What Works
*   **Graphics Acceleration (QE/CI):** Full 1536MB VRAM recognized, transparent Dock, and smooth UI animations.
*   **HDMI Display Output:** Works perfectly by connecting the HDMI cable after booting to the Desktop (Hotplug). Screen tearing/flickering is resolved via the `igfxagdc=0` boot argument.
*   **Keyboard:** Keyboard works smoothly via `VoodooPS2Controller.kext`.
*   **Networking:** Wi-Fi (via HeliPort/itlwm) and Ethernet (LAN) work out of the box.
*   **Audio:** Internal speakers and headphone jack work properly.
*   **USB Ports:** All USB 2.0 / USB 3.0 ports mapped and functional.

### 🚫 What Doesn't Work / Disabled
*   **Nvidia dGPU (GTX 950M):** Unsupported due to macOS lacking Nvidia Optimus support. Kept disabled for maximum battery life and lower heat.
*   **Touchpad (Trackpad):** Disabled / Not working. (ASUS GL552VX utilizes an I2C-HID trackpad which requires the VoodooI2C suite and GPIO pinning to function. It is currently excluded from this EFI).
*   **Battery Status/Indicator:** Currently disabled (`SMCBatteryManager.kext` is set to `False` in `config.plist`).

---

## How to use the External HDMI Screen
1. Boot the laptop normally into the macOS Desktop.
2. Plug the HDMI cable connecting the laptop to your external monitor.
3. The display will blink briefly and transition output to the external screen smoothly without any flickering, tearing, or black screen on the laptop.
