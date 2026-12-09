<p align="center">
  <img src="suvkernel-mark.svg" width="120" alt="Suvkernel">
</p>

<h1 align="center">Suvkernel</h1>

<p align="center">
  Linux 6.18 for the Redmi Note 12 Pro 5G / POCO X5 Pro 5G (<code>redwood</code>, Snapdragon 778G, SM7325)
</p>

Suvkernel moves Qualcomm's lahaina/yupik platform from the 6.12 CLO kernel
onto Android Common Kernel `android17-6.18`, with `android17-6.18-lts` merged
in. It is used daily on PixelOS 17 and AOSPA, and supports HyperOS 4 ports.

| | |
|---|---|
| Latest | [Suvkernel 4.5](https://github.com/Suvkernel/redwood-6.18-kernel/releases/latest) (Linux 6.18.67, build #107) |
| Base | ACK `android17-6.18` + `android17-6.18-lts` |
| Platform | Qualcomm common kernel and soc-repo drivers from 6.12 (built as modules) |
| Root | Works with the KernelSU LKM for `android17-6.18` |

## Repositories

| Repository | Contents |
|---|---|
| [redwood-6.18-kernel](https://github.com/Suvkernel/redwood-6.18-kernel) | Kernel source, `build.sh` and releases |
| [redwood-6.18-modules](https://github.com/Suvkernel/redwood-6.18-modules) | Vendor modules: display, GPU, audio, camera, video, Wi-Fi, data, securemsm and redwood drivers |
| [redwood-6.18-devicetrees](https://github.com/Suvkernel/redwood-6.18-devicetrees) | SoC and redwood devicetrees (dtb and dtbo) |
| [device_xiaomi_redwood-kernel-6.18](https://github.com/Suvkernel/device_xiaomi_redwood-kernel-6.18) | Prebuilt Image, modules, dtb and dtbo for ROM builds |
| [device_xiaomi_redwood](https://github.com/Suvkernel/device_xiaomi_redwood/tree/seventeen) | Android device tree for PixelOS 17 (`seventeen`) |

## Install

Download the zip from the [latest release](https://github.com/Suvkernel/redwood-6.18-kernel/releases/latest),
check it against its `.sha256` file, and flash it as an AnyKernel3 zip. You
need a ROM built for the 6.18 kernel: PixelOS 17 (`seventeen`), AOSPA (`6.18`) or a
HyperOS 4 port. The same zip works on all of them: it detects HyperOS and adds the
modules HyperOS needs only there.
Don't flash it over a 5.4 ROM.

## Build

```sh
git clone https://github.com/Suvkernel/redwood-6.18-kernel
cd redwood-6.18-kernel
BUILD_NUMBER=1 ./build.sh
```

`build.sh` downloads its own pinned toolchain. It builds the kernel, the
modules, `dtbo.img` and a flashable zip into `dist/`.

Maintained by [@suvojeet-sengupta](https://github.com/suvojeet-sengupta).
