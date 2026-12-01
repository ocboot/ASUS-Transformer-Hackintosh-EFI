# ASUS Transformer — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-Intel-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-1-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **ASUS Transformer** (Laptop, Intel).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **ASUS Transformer 3 Pro T303UA** | - | - | macOS | [Download 7z](https://github.com/ocboot/ASUS-Transformer-Hackintosh-EFI/releases/download/latest/ASUS-Transformer-3-Pro-T303UA-EFI.7z) · [Details](https://ocboot.com/asus-transformer-3-pro-t303ua-efi/) |

## Model Notes & BIOS Settings

### ASUS Transformer 3 Pro T303UA

Set DVMT Pre-Allocated in BIOS to 128MB.

Thunderbolt port is unreliable and sometimes fails to detect devices; touchscreen does not work.

Wi-Fi does not support 5GHz networks.

CFG Lock, Variable: 0x78
`setup_var_3 0x78 0x0`

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/ASUS-Transformer-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
