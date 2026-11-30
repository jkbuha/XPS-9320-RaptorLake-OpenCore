# Dell XPS 13 Plus 9320 macOS Tahoe with OpenCore

<!-- Add a screenshot as ./screenshot/screen.jpg -->

# Details

| OpenCore Version | 1.0.8 |
| --- | --- |
| macOS Version | 26.7.3 (Tahoe) |
| SMBios | MacBookAir9,1 |
| iGPU driver | [WhateverXe](https://github.com/jkbuha/WhateverXe/tree/xps-unified) (`xps-unified`) + WhateverXe Graphics |

# Hardware Specifications

| Hardware | Specification | Status |
| --- | --- | --- |
| CPU | Intel Core i7-1360P (Raptor Lake-P, 4P + 8E) | ✅ Working |
| RAM | LPDDR5 32GB | ✅ Working |
| GPU | Intel Iris Xe Graphics (`8086:A7A0`, 96 EU) | ✅ Working (Metal 2, 1536 MB) |
| Display | 13.4" 1920 x 1200 FHD+ eDP | ✅ Working |
| Audio | SoundWire: 2× RT1316 amplifiers + RT714 microphones (cAVS DSP) | ✅ Working (AudShim, speakers + mic) |
| WiFi | Intel AX211 (CNVi, `8086:51F1`) | ✅ Working ([ForbiddenItlwm](https://github.com/retropineaple/ForbiddenItlwm) 0.7.0-alpha.3, AirDrop both ways) |
| Bluetooth | Intel AX211 | ✅ Working (BTLEAdvFixup: Continuity, Universal Clipboard) |
| SSD | Crucial P3 2TB | ✅ Working |
| Keyboard | - | ✅ Working |
| Trackpad | I2C haptic touchpad | ✅ Working (VoodooI2C, interrupt mode) |
| USB-C / Thunderbolt 4 | 2 ports | ✅ Working (USBToolBox map) |
| Webcam | MIPI (IPU6) camera | ❌ Not Working |
| Fingerprint Sensor | - | ❌ Not Working |
| Sleep / S4 | Hibernation (`hibernatemode 25`) | ✅ Working |
| Display sleep / wake | - | ✅ Working |

# Overview

The XPS 13 Plus 9320 now runs macOS Tahoe with **native Iris Xe acceleration**, using b00t0x's
[WhateverXe](https://github.com/b00t0x/WhateverXe) and the XPS fixes collected on the `xps-unified` branch of
[jkbuha/WhateverXe](https://github.com/jkbuha/WhateverXe/tree/xps-unified). That is the same kext used by the
[XPS 17 9720 repo](https://github.com/jkbuha/XPS-9720-AlderLake-OpenCore); the two laptops differ only in boot-args.
The same kext also runs the XPS 13 9310 (Tiger Lake, Iris Xe `8086:9A49`), with Tiger Lake-specific fixes
(POSH context repair, hardware-encode guard) enabled only there.

Built-in audio works through **AudShim**, a small kext that talks to the cAVS DSP, SoundWire, the RT1316 amplifiers
and the RT714 microphones (Intel SOF firmware + topology), plus its `XeSpeakers` audio plug-in for macOS.

# Graphics (WhateverXe)

Graphics needs both halves of WhateverXe:

1. `EFI/OC/Kexts/WhateverXe.kext` (in this repo): the Lilu plugin, built from `xps-unified` (WhateverXe 0.8.5 base). The `xps-unified` branch itself has since moved to the 0.8.6 base, verified on this laptop (Metal 2, 1536 MB); the kext here will follow in a later update.
2. **WhateverXe Graphics** 0.4.4 with this repo's 0.8.5-base kext (0.4.5 for a 0.8.6-base build) (Apple's Tiger Lake driver bundles, installed into `/Library/Extensions` after macOS is installed).

As in the WhateverXe 0.8.3 setup, AMFI stays on: [AMFIAnchor](https://github.com/b00t0x/AMFIAnchor) 0.1.2 and `AMFIAnchorInjector.kext` (the Graphics signing CA) load right after Lilu, in place of AMFIPass, whose entry is left disabled.
   Follow the installation steps in the [WhateverXe README](https://github.com/b00t0x/WhateverXe).

Boot-args specific to this machine:

| Boot-arg | Purpose |
| --- | --- |
| `-wex-resume-park` | Parks the firmware eDP scanout on hibernation resume so the display comes back cleanly |
| `audshimcapdb=6` | AudShim speaker gain cap (dB) |
| `hpmepp=64 hpmauto=0 hpmcst=0 hpmd3=1 hpmbt=1` | HybridPM power-management tuning (`hpmbt=1` keeps Bluetooth out of reset) |
| `ctrsmt=off` | CpuTopologyRebuild: no SMT on the P-cores (with IntelHybridCores) |
| `-wex-noccs` | WhateverXe: keep compute off the Compute Command Streamer (b00t0x/WhateverXe#163) |
| `-wex-s0-csb-resync` | WhateverXe: S0 deep-idle wake handling of the context-status buffer (#171) |
| `-btleadv -btleadvnodupfilter` | BTLEAdvFixup: Continuity advertising, incl. iPhone → Mac Universal Clipboard |
| `-itlawdl*`, `itlawdl*=` | ForbiddenItlwm AWDL (AirDrop) options |

The 9320's firmware leaves the internal panel's port in "mode 0"; the `xps-unified` build admits it through the
protected AUX lease, so **no extra flag is needed** (the 9720 uses `-wex-panel-handoff` instead).

# SMBIOS

The serial number, MLB, SystemUUID and ROM in `config.plist` are **blank**. Generate your own before booting:

1. Run [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) and generate a `MacBookAir9,1` SMBIOS.
2. Fill `PlatformInfo > Generic > SystemSerialNumber`, `MLB`, `SystemUUID`, and set `ROM` to your Wi-Fi/NIC MAC (6 bytes).
3. Check the serial is **not** valid on Apple's coverage site before using iCloud/iMessage.

# BIOS Settings

| Setting | Option |
| --- | --- |
| SATA/NVMe Operation | AHCI/NVMe (not RAID) |
| Fast Boot | Thorough |
| Secure Boot | Disabled |
| TPM 2.0 Security | Disabled |
| Intel SGX | Disabled |
| VT for Direct I/O | Disabled |
| Fingerprint Reader | Disabled |

# UEFI IFR edits

As with the other XPS repos, disable `CFG_LOCK` with modGRUBshell before installing. **Check the variable offsets
against your own BIOS version's IFR dump**; they change between Dell BIOS releases.

# Sleep / Hibernation

Hibernation (`sudo pmset -a hibernatemode 25`) works: the machine powers off fully and resumes into the same session,
with WhateverXe's `-wex-resume-park` handling the display hand-over. `HibernationFixup` is included.

# Rollback

Keep a known-good copy of your EFI. A simple pattern used on this machine: keep the previous `WhateverXe.kext` and
`config.plist` in a folder on the EFI and a small script that copies them back, which you can run from Recovery,
from macOS, or from a Linux install (`/boot/efi`) if macOS won't boot.

# Known Issues

- MIPI (IPU6) webcam and fingerprint reader are not supported.
- HDMI/DP **audio** from the iGPU is untested here. It works on the sister XPS 17 9720 (Alder Lake) with WhateverXe's
  `-wex-hdmi-audio` and SimpleHDA ([b00t0x/WhateverXe#124](https://github.com/b00t0x/WhateverXe/issues/124)).
- **GPU hangs** (for example during a video wallpaper or screensaver) used to freeze the screen until a reboot. Since
  WhateverXe `xps-unified` 1ff94f4 the GPU recovers: expect a stall of about 10 seconds, after which the desktop
  continues. The app whose GPU work hung loses that work and gets a GPU timeout error.
- **Undervolting:** keep the System Agent and I/O planes at 0 mV with the iGPU in use. Negative SA/IO offsets caused
  silent single-bit memory corruption (APFS damage) on the sister XPS 17 9720 while CPU/Cache offsets were fine.

# Credits

acidanthera (OpenCore, Lilu, VirtualSMC, AppleALC, HibernationFixup, RestrictEvents, BrightnessKeys),
[b00t0x](https://github.com/b00t0x/WhateverXe) (WhateverXe), zxystd (itlwm / IntelBluetoothFirmware), retropineaple (ForbiddenItlwm, BTLEAdvFixup), rodgod-rr (IntelHybridCores),
VoodooI2C team, [JulioNectar](https://github.com/JulioNectar/Hackintosh-XPS13Plus-IrisXe-Tahoe) (AudShim, XPS 13 Plus Tahoe work),
anv1552 / Thatisjigen (HybridPM), dhinakg (AMFIPass), b00t0x (AMFIAnchor), USBToolBox.

# Donate

If you like and use this project, feel free to contribute anything you can below:

Paypal: https://paypal.me/jkbuha

Bitcoin: bc1qjuy6hy5shqqdnyzzcjlc2h4ua47gpugphuxdae
