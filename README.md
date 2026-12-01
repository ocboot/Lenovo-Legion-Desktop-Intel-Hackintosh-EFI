# Lenovo Legion Desktop Intel — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-Intel-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-3-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **Lenovo Legion Desktop Intel** (Desktop, Intel).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **Lenovo Legion 7000-28ICB** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-Legion-Desktop-Intel-Hackintosh-EFI/releases/download/latest/Lenovo-Legion-7000-28ICB-EFI.7z) · [Details](https://ocboot.com/lenovo-legion-blade-7000-28icb-efi/) |
| **Lenovo Legion 9000-34IMZ** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-Legion-Desktop-Intel-Hackintosh-EFI/releases/download/latest/Lenovo-Legion-9000-34IMZ-EFI.7z) · [Details](https://ocboot.com/lenovo-legion-blade-9000-34imz-efi/) |
| **Lenovo Y520T 25IKL** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-Legion-Desktop-Intel-Hackintosh-EFI/releases/download/latest/Lenovo-Y520T-25IKL-EFI.7z) · [Details](https://ocboot.com/lenovo-y520t-25ikl-efi/) |

## Model Notes & BIOS Settings

### Lenovo Legion 7000-28ICB

Configured for iGPU installation via HDMI. In BIOS, set iGPU memory (DVMT Pre-Allocated) to 128MB and Primary Video Output to IGD.

Note: Audio defaults to HDMI output; onboard audio has not been tested separately.

### Lenovo Legion 9000-34IMZ

Lenovo Legion 9000-34IMZ OEM desktop with an added RX 580 dGPU.

Very straightforward setup: 10th Gen platform with a native/OOB dGPU.

Equipped with a Broadcom BCM4360 wireless card for working Wi-Fi, Bluetooth, and AirDrop/Handoff.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/Lenovo-Legion-Desktop-Intel-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
