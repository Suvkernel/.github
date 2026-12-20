<p align="center">
  <img src="suvkernel-mark.svg" width="120" alt="Suvkernel">
</p>

<h1 align="center">Suvkernel</h1>

<p align="center">
  Modern Android Common Kernels for the Redmi Note 12 Pro 5G / POCO X5 Pro 5G (<code>redwood</code>, Snapdragon 778G, SM7325)
</p>

Suvkernel moves Qualcomm's lahaina/yupik platform from its 5.4 and 6.12 CLO
kernels onto current Android Common Kernels. Two kernels are maintained:

| | Linux 6.18 (stable) | Linux 7.3 (stable beta) |
|---|---|---|
| Latest | [Suvkernel 4.9.1](https://github.com/Suvkernel/redwood-6.18-kernel/releases/latest) (6.18.68, build #141) | [Suvkernel 4.9 Stable Beta](https://github.com/Suvkernel/redwood-7.3-kernel/releases/latest) (7.3.5, build #69) |
| Base | ACK `android17-6.18` + `android17-6.18-lts` | ACK `android18-7.3` + `android18-7.3-lts` |
| Root | KernelSU LKM for `android17-6.18` | KernelSU-Next built in, SUSFS module |
| ROMs | PixelOS 17, AOSPA, HyperOS 4 ports | PixelOS 17.2 (QPR2) |

Both use the Qualcomm common kernel and soc-repo drivers built as modules,
EAS with schedutil, the CASS scheduler module and the TEO cpuidle governor.

## Repositories

Linux 7.3

| Repository | Contents |
|---|---|
| [redwood-7.3-kernel](https://github.com/Suvkernel/redwood-7.3-kernel) | Kernel source, `build.sh` and releases |
| [redwood-7.3-modules](https://github.com/Suvkernel/redwood-7.3-modules) | Vendor modules: display, GPU, audio, camera, video, Wi-Fi, data, securemsm and redwood drivers |
| [redwood-7.3-devicetrees](https://github.com/Suvkernel/redwood-7.3-devicetrees) | SoC and redwood devicetrees (dtb and dtbo) and the port status |
| [device_xiaomi_redwood-kernel-7.3](https://github.com/Suvkernel/device_xiaomi_redwood-kernel-7.3) | Prebuilt Image, modules, dtb and dtbo for ROM builds |

Linux 6.18

| Repository | Contents |
|---|---|
| [redwood-6.18-kernel](https://github.com/Suvkernel/redwood-6.18-kernel) | Kernel source, `build.sh` and releases |
| [redwood-6.18-modules](https://github.com/Suvkernel/redwood-6.18-modules) | Vendor modules |
| [redwood-6.18-devicetrees](https://github.com/Suvkernel/redwood-6.18-devicetrees) | SoC and redwood devicetrees (dtb and dtbo) |
| [device_xiaomi_redwood-kernel-6.18](https://github.com/Suvkernel/device_xiaomi_redwood-kernel-6.18) | Prebuilt Image, modules, dtb and dtbo for ROM builds |

Android

| Repository | Contents |
|---|---|
| [device_xiaomi_redwood](https://github.com/Suvkernel/device_xiaomi_redwood) | Android device tree for PixelOS 17 |
| [vendor_xiaomi_redwood](https://github.com/Suvkernel/vendor_xiaomi_redwood.) | Vendor blobs for the device tree |
| [SuvParts](https://github.com/Suvkernel/SuvParts) | Control app: charge limit, live charging watts, DC dimming, battery health |

## Install

Download the zip from the kernel's releases, check it against its SHA-256,
and flash it as an AnyKernel3 zip from a rooted system. You need a ROM built
for the 6.18 kernel (the 7.3 kernel runs on the same ROMs). Don't flash
either over a 5.4 ROM. User data is not modified.

## Build

```sh
git clone https://github.com/Suvkernel/redwood-7.3-kernel   # or redwood-6.18-kernel
cd redwood-7.3-kernel
BUILD_NUMBER=1 ./build.sh
```

`build.sh` downloads its own pinned toolchain. It builds the kernel, the
modules, `dtbo.img` and a flashable zip.

Maintained by [@suvojeet-sengupta](https://github.com/suvojeet-sengupta).
