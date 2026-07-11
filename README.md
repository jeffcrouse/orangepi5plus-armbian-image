# Orange Pi 5 Plus — working Armbian rk35xx-vendor image

A locally-built Armbian image for the **Orange Pi 5 Plus (Rockchip RK3588)** that boots
correctly, published because the official release does not.

## The problem

`Armbian_26.5.1_Orangepi5-plus_trixie_vendor_6.1.115_minimal.img.xz` (the official release,
checksum `6accbb485f8437920f3b16f0b0f5c49e4dce79374c89e2eab1307f936aaa7377`) fails to boot with
`No valid device tree binary found`. Its embedded `u-boot.itb` has a **zero-byte FDT**
sub-image (`dumpimage -l u-boot.itb` shows the `fdt` entry at `Data Size: 0 Bytes`). This is
tracked upstream at [armbian/build#9897](https://github.com/armbian/build/issues/9897) — the
maintainer confirmed he can't reproduce it in his own local builds either, which points at
something specific to Armbian's release/CI pipeline rather than the vendor u-boot source.

## The fix

Building the exact same source locally (not through Armbian's CI) produces a working image —
its `u-boot.itb` has a real 19,745-byte FDT. Build recipe used:

```sh
git clone --depth 1 https://github.com/armbian/build.git
cd build
./compile.sh PREFER_DOCKER=yes KERNEL_CONFIGURE=no KERNEL_BTF=no \
  BOARD=orangepi5-plus BRANCH=vendor RELEASE=trixie BUILD_MINIMAL=yes
```

This repo's release holds the resulting image so nobody else has to spend the build time (a
full Docker-based kernel + rootfs build) to get a working board.

## Release contents

- `orangepi5plus-armbian-26.08-trunk-vendor-trixie.img.xz` — the image, xz-compressed
- matching `.sha256` checksum file

Flash the decompressed `.img` to eMMC/SD the normal Armbian way (`balena-etcher`,
`dd`, or Armbian's own installer once booted).

## Known-working configuration

- Board: Orange Pi 5 Plus
- Kernel: `6.1.115-vendor-rk35xx` (BSP/vendor kernel, rkmpp hardware video decode intact)
- GPU: Panthor (open-source Mali driver)
- Verified: boots from eMMC (`armbian-install` → eMMC target), GPU/EGL/GBM rendering,
  hardware H.264/HEVC/VP9/AV1 decode via rkmpp, DRM/KMS display output.

## A second gotcha if you're using GstWPE / any GL-based GStreamer pipeline

Even after fixing the boot issue, this Armbian rk35xx-vendor image does **not** install
`gstreamer1.0-gl` by default. Without it, the `glupload` element isn't registered, so any
pipeline like `wpesrc ! glupload ! appsink` silently fails to link — GStreamer logs a generic
`no element "glupload"` / `streaming stopped, reason not-linked` pair, `wpesrc`'s output pad
never connects to anything downstream, and consumers see nothing but an unhelpful
"preroll failed"-type timeout, no crash, no obvious error pointing at the missing package.

Fix: `sudo apt install gstreamer1.0-gl`.

## Contributing

If you hit other rough edges on this image (or this board/branch/release combo in general),
open an issue here — happy to fold in fixes for anyone else landing on this repo.
