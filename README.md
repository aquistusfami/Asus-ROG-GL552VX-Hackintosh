# ASUS ROG GL552VX Hackintosh - macOS Tahoe (macOS 26)

OpenCore EFI configuration for running **macOS Tahoe (macOS 26)** on the **ASUS ROG GL552VX** gaming laptop. This EFI is fully optimized for hardware compatibility, featuring a Kaby Lake graphics spoof for smooth UI acceleration, native Broadcom Wi-Fi & Bluetooth with AirDrop/Handoff, working battery status, and high-resolution external HDMI display output.

> [!NOTE]  
> This EFI configuration is created using OpenCore 1.x. Make sure to backup your original EFI before testing.

> [!IMPORTANT]
> Make sure to generate your own unique SMBIOS (MacBookPro16,1) before using this EFI in production. For more details, refer to the [Dortania PlatformInfo Guide](https://dortania.github.io/OpenCore-Install-Guide/config.plist/skylake.html#platforminfo).

---

## 💻 Hardware Specifications

| Component | Details |
| :--- | :--- |
| **Model** | ASUS ROG GL552VX |
| **CPU** | Intel Skylake Core i5-6300HQ (4 cores, 4 threads, 2.3 GHz - Turbo 3.2 GHz) |
| **iGPU** | Intel HD Graphics 530 (Spoofed as Kaby Lake HD 630 - 1536 MB VRAM) |
| **dGPU** | Nvidia GeForce GTX 950M (Completely disabled via SSDT & boot-arg for battery & thermal efficiency) |
| **Memory (RAM)** | 8 GB DDR4 |
| **Wi-Fi & Bluetooth** | **Broadcom BCM94352Z (Dell DW1560)** M.2 NGFF Card *(Upgraded from Intel)* |
| **Internal Screen** | 15.6 inch (1366 x 768 px) |
| **External HDMI** | Supported high-resolution output (tested up to 2K @ 60Hz with HiDPI support) |
| **Ethernet** | Realtek RTL8111 Gigabit Ethernet |
| **Audio** | Realtek ALC233 (Layout ID 3, 13, 27, or 29) - Working Speakers & Headphone Jack |

---

## 🟢 Status (What Works & What Doesn't)

### ✅ What Works
*   **Wi-Fi & Bluetooth (Broadcom DW1560):** 
    *   Fully functional under **macOS Tahoe (macOS 26)** using OpenCore Legacy Patcher (OCLP-Plus) root patch + AMFIPass.
    *   Native Apple Wi-Fi menu bar control *(No HeliPort app required!)*.
    *   **AirDrop, Handoff, Universal Clipboard** (Copy on iPhone ➔ Paste on Mac) work natively.
    *   Broadcom device spoofed to `pci14e4,43a0` at PCI path `PciRoot(0x0)/Pci(0x1c,0x0)/Pci(0x0,0x0)`.
    *   Bluetooth sleep/wake crash issue **100% resolved**.
*   **Graphics Acceleration (QE/CI):** Full 1536 MB VRAM recognized, transparent Dock, smooth Metal UI animations.
*   **Battery Status:** Working percentage indicator via `SMCBatteryManager.kext` + `ECEnabler.kext`.
*   **HDMI Display Output:** Plug-and-play high-res display output. Screen tearing and flickering resolved via `igfxagdc=0`.
*   **Keyboard:** Full shortcut keys and typing via `VoodooPS2Controller.kext`.
*   **Ethernet:** Realtek RTL8111 Gigabit LAN working out of the box.
*   **Sleep & Wake:** Smooth S3 sleep/wake cycle configured (`standby 0`, `proximitywake 0`).

### 🚫 What Doesn't Work / Disabled
*   **Nvidia dGPU (GTX 950M):** Disabled due to lack of macOS Optimus support.
*   **Touchpad (Trackpad):** Disabled / Excluded (ASUS I2C-HID trackpad requires VoodooI2C GPIO pinning).
*   **iPhone Mirroring:** Not supported by Apple on Intel Macs without a physical T2 Security Chip or Apple Silicon.

---

## 🛠️ macOS Tahoe Broadcom Wi-Fi Setup Notes

To enable the Broadcom BCM94352Z (DW1560) card on macOS Sonoma, Sequoia, and Tahoe:

1. **EFI Kexts Included:**
   - `AirportBrcmFixup.kext`
   - `BrcmPatchRAM3.kext` & `BrcmFirmwareData.kext`
   - `BlueToolFixup.kext`
   - `AMFIPass.kext`
   - `IOSkywalkFamily.kext` & `IO80211FamilyLegacy.kext` (Downgraded wireless stack)
2. **Config.plist Patches:**
   - `com.apple.iokit.IOSkywalkFamily` blocked under `Kernel -> Block`.
   - `csr-active-config` set to `03080000` (SIP disabled for root patching).
   - Boot-args include `-amfipassbeta` and `brcmfx-country=VN`.
   - Device spoof: `PciRoot(0x0)/Pci(0x1c,0x0)/Pci(0x0,0x0)` set to `compatible = pci14e4,43a0`.
3. **OCLP Root Patching:**
   - Run **OCLP-Plus** app and select **Post-Install Root Patch**.
   - Perform a **Reset NVRAM** on boot to clear PCI cache and apply patches.
