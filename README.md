# Raspberry Pi 5 Kernel Builder for Arch Linux ARM

An automated Linux kernel builder for the Raspberry Pi 5 running Arch Linux ARM (AArch64). This project uses GitHub Actions to compile and package the Raspberry Pi kernel into native Arch Linux packages without requiring a local build environment.

## Kernel Specifications

| Component | Details |
|---|---|
| Kernel version | 7.3.7 |
| Architecture | AArch64 (ARM64) |
| Target hardware | Raspberry Pi 5 |
| Distribution | Arch Linux ARM |
| Kernel source | raspberrypi/linux |
| Source branch | rpi-7.3.y |
| Kernel configuration | bcm2712_defconfig |
| Memory page size | 16 KiB |
| Package format | .pkg.tar.zst |
| Build environment | Native ARM64 |
| Build platform | GitHub Actions |

## Features

- Native ARM64 kernel compilation.
- Raspberry Pi-specific kernel sources.
- Strict Linux 7.3.7 version enforcement.
- 16 KiB memory page configuration.
- Raspberry Pi 5 hardware support.
- Wi-Fi and Bluetooth kernel driver support.
- Btrfs and EXT4 filesystem support.
- Kernel modules and device tree binaries.
- Kernel headers for external module compilation.
- Native Pacman package installation.
- Offline package installation.
- SHA256 package verification.
- Independent kernel installation to preserve the existing kernel.
- No local compilation required.
- No Void Linux or XBPS dependencies.

## Building

1. Fork or clone this repository.
2. Open the Actions tab on GitHub.
3. Select **Build Arch Linux ARM Pi 5 kernel 7.3.7**.
4. Click **Run workflow**.
5. Wait for the compilation and packaging process to complete.
6. Download the generated artifact from the completed workflow.

The workflow uses a native ARM64 GitHub Actions runner and an Arch Linux ARM container.

## Build Artifacts

The workflow is designed to generate the following files:

- `linux-rpi5-test-7.3.7-1-aarch64.pkg.tar.zst`
- `linux-rpi5-test-headers-7.3.7-1-aarch64.pkg.tar.zst`
- `SHA256SUMS`
- `kernel-commit.txt`
- `PKGBUILD`

The kernel commit file records the exact source revision used during compilation.

## Installation

Extract the downloaded artifact on your Raspberry Pi 5.

Verify the package integrity:

```bash
sha256sum -c SHA256SUMS
```

Install the kernel and headers:

```bash
sudo pacman -U \
  linux-rpi5-test-7.3.7-1-aarch64.pkg.tar.zst \
  linux-rpi5-test-headers-7.3.7-1-aarch64.pkg.tar.zst
```

The custom kernel is installed alongside the existing kernel.

## Boot Configuration

For installations using the native Raspberry Pi firmware boot process, ensure that the boot partition is mounted at `/boot`.

Back up your existing boot configuration:

```bash
sudo cp /boot/config.txt /boot/config.txt.backup
```

Edit the configuration:

```bash
sudo nano /boot/config.txt
```

Add or update the kernel setting under the applicable Raspberry Pi 5 section:

```ini
[pi5]
kernel=kernel_2712-test.img
```

Ensure that the device tree files and initramfs, if required, are compatible with the new kernel before rebooting.

Installations using U-Boot, GRUB or another bootloader may require different configuration.

Reboot:

```bash
sudo reboot
```

## Verification

Check the running kernel:

```bash
uname -r
```

Expected kernel release:

```text
7.3.7-archrpi5
```

Verify the memory page size:

```bash
getconf PAGE_SIZE
```

Expected output:

```text
16384
```

## Uninstallation

Restore the original boot configuration:

```bash
sudo cp /boot/config.txt.backup /boot/config.txt
sudo reboot
```

After confirming that the original kernel is running, remove the custom packages:

```bash
sudo pacman -R linux-rpi5-test-headers linux-rpi5-test
```

## Repository Structure

```text
.
├── .github/
│   └── workflows/
│       └── build-rpi5.yml
└── README.md
```

The GitHub Actions workflow is self-contained. Build dependencies, kernel configuration and the PKGBUILD are handled automatically.

## Upstream Projects

- [Linux Kernel](https://kernel.org/)
- [Raspberry Pi Linux Kernel](https://github.com/raspberrypi/linux)
- [Arch Linux ARM](https://archlinuxarm.org/)
- [GitHub Actions](https://github.com/features/actions)

## Disclaimer

This is an unofficial and experimental kernel builder for Arch Linux ARM. It is not affiliated with Arch Linux ARM or Raspberry Pi.

Successful compilation does not guarantee hardware compatibility or successful booting. Always retain a known-working kernel and back up your boot configuration before installing a custom kernel.

The requested kernel version must be available in the upstream Raspberry Pi kernel source history for the workflow to complete successfully.

## License

The Linux kernel is licensed under GPL-2.0, subject to the licensing terms of its individual components.

## Maintainer

Ryan
