# Void Linux Raspberry Pi 5 kernel 7.3.6

Builds exclusively through a manually triggered GitHub Actions workflow. A native
ARM64 runner compiles the kernel inside the official Void Linux container. The
artifact contains an offline XBPS repository for a Raspberry Pi 5 Model B.

## Run on GitHub

1. Extract this kit into the root of a GitHub repository and commit its contents.
   Make sure `.github/workflows/build-rpi5.yml` is included on the default branch.
2. On the Pi, run `xbps-uhelper arch`. In GitHub, open **Actions → Build Void Pi 5
   kernel 7.3.6 → Run workflow**. Use **glibc** for `aarch64` or **musl** for
   `aarch64-musl`.
3. Download the completed run's **void-pi5-7.3.6-…-offline** artifact. Extract
   the GitHub ZIP and copy the inner `.tar.gz` to the Pi or to a USB drive.
4. Extract the tarball on the Pi and follow its `OFFLINE.md`.

The build pins the exact 7.3.6 Raspberry Pi source revision from the `rpi-7.3.y` branch and checks the archive SHA-256 before extraction. The
kernel uses the upstream Pi 5 board configuration, with 16 KiB pages, and has
a unique `7.3.6-voidpi5test` module directory. The kit creates independent
XBPS packages and does not invoke Void's standard boot-file replacement hooks.

The build uses the standard Ubuntu ARM64 runner. Private repository runs draw
from your account's included GitHub Actions minutes.
