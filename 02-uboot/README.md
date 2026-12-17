# Homework 02 - Build U-Boot for Raspberry Pi

## Project summary

The goal of this homework is to build U-Boot from source for a Raspberry Pi, prepare the files needed by the Raspberry Pi firmware, write those files to a FAT32 SD card, and verify that U-Boot starts on the physical board through a serial console.

The course example targets a Raspberry Pi 4. My target is a **Raspberry Pi 3 Model B v1.2**, so I selected Pi 3 firmware and device-tree files. The Pi 3 has a 64-bit ARMv8-capable processor, so I built the 64-bit ARM version of U-Boot.

## Hardware and software used

- Host: Ubuntu laptop
- Target: Raspberry Pi 3 Model B v1.2
- U-Boot source release: `v2026.07`
- U-Boot source URL used: `https://git.u-boot-project.org/u-boot/u-boot.git`
- Cross-toolchain: Bootlin AArch64 GNU/Linux, GCC 15.3.0
- U-Boot configuration: `rpi_arm64_defconfig`
- U-Boot build directory: `build/`
- Raspberry Pi firmware source: `https://github.com/raspberrypi/firmware.git`
- Serial adapter: CP2102 USB-to-TTL, 115200 baud

The homework names `https://source.denx.de/u-boot/u-boot.git` as the upstream URL and gives `v2024.10` as an example release. I used the URL and `v2026.07` shown above. I record the exact source and release for reproducibility.

## Part 1 - Build the U-Boot binaries

### Task 1.1 - Clone U-Boot

I cloned one known release with shallow history:

```bash
git clone --depth=1 --branch v2026.07 \
  https://git.u-boot-project.org/u-boot/u-boot.git
```

- `git clone` downloads a repository.
- `--branch v2026.07` checks out the selected U-Boot release.
- `--depth=1` downloads a shallow slice of history instead of every historical commit.

A shallow clone is faster and uses less storage when I only need to build one version. A full clone is useful when I need to inspect history, compare older commits, use `git bisect`, or work with many branches. Checking out a release tag directly produced Git's **detached HEAD** notice. That is expected for a tag checkout; it is not a clone error.

### Task 1.2 - Identify the board and configuration

My board is a Raspberry Pi 3 Model B v1.2. It can run 64-bit ARM software. U-Boot v2026.07 documents both a Pi 3-specific 64-bit configuration, `rpi_3_defconfig`, and the multi-board 64-bit configuration, `rpi_arm64_defconfig`. I used `rpi_arm64_defconfig`, which supports the Pi 3 Model B and uses the device tree provided by Raspberry Pi firmware.

The Pi 2 Model B DTB naming example in the assignment is `bcm2836-rpi-2-b.dtb`.

### Task 1.3 - Install and verify the cross-toolchain

A cross-toolchain runs on my laptop but produces machine code for the target processor. U-Boot also uses native host tools that run on the laptop itself.

I used the Bootlin AArch64 toolchain. I added its `bin` directory to `PATH` and selected the toolchain prefix and target architecture:

```bash
export PATH="$HOME/embedded/iomico_class/lecture_1/aarch64--glibc--stable-2026.08-1/bin:$PATH"
export CROSS_COMPILE=aarch64-linux-
export ARCH=arm64
```

`PATH` lets the shell find the compiler. `CROSS_COMPILE` tells U-Boot to use tool names beginning with `aarch64-linux-`, such as `aarch64-linux-gcc`. `ARCH=arm64` selects 64-bit ARM for U-Boot's build system. The prefix must match the compiler actually installed; Debian's compiler example may use a different prefix, `aarch64-linux-gnu-`.

I verified the compiler with:

```bash
aarch64-linux-gcc --version
```

It reported Bootlin GCC 15.3.0. The build also required host-side tools and development libraries. Missing `cc`, Bison, Flex, OpenSSL headers, GnuTLS headers, and Ninja caused earlier setup/build attempts to stop. These are host build dependencies; they are different from the AArch64 cross-compiler.

### Task 1.4 - Configure an out-of-tree build

From the U-Boot source directory, I configured the build with:

```bash
make O=build rpi_arm64_defconfig
```

`O=build` places generated configuration and build files in a separate `build/` directory, keeping them out of the source files. `rpi_arm64_defconfig` is a starting configuration for supported 64-bit Raspberry Pi boards. The command succeeded and reported that `.config` was written.

Configuration selects build options; it does not compile the complete U-Boot binary by itself.

### Task 1.5 - Select the target compiler and architecture

Before building, I exported:

```bash
export CROSS_COMPILE=aarch64-linux-
export ARCH=arm64
```

These variables must be set in the shell that runs `make`. They remain set when I change directories in the same terminal, but a new terminal needs the exports again.

### Task 1.6 - Build and collect outputs

I built U-Boot with parallel jobs. From the source directory, the equivalent command is:

```bash
make O=build -j$(nproc)
```

I also ran `make -j$(nproc)` from inside `build/`. `nproc` reports the number of available processing units; `-j` allows `make` to compile several jobs in parallel.

The build produced:

- `build/u-boot.bin` - the U-Boot executable image loaded by the Raspberry Pi firmware.
- `build/arch/arm/dts/bcm2837-rpi-3-b.dtb` - the Pi 3 Model B DTB produced by the U-Boot build.

I collected these files in `02-uboot/`. The Pi firmware checkout separately supplied `bcm2710-rpi-3-b.dtb`; this is a different file from a different source tree. I kept both under their original names rather than replacing one with the other. The U-Boot checkout was exactly at tag `v2026.07` (short commit `ece349ad`).

The Pi 2 Model B DTB naming pattern is `bcm2836-rpi-2-b.dtb`.

## Part 2 - Prepare the Raspberry Pi boot files

### Task 2.1 - Fetch Raspberry Pi firmware

I cloned the Raspberry Pi firmware repository as a shallow checkout of its `master` branch:

```bash
git clone --depth=1 --single-branch --branch master \
  https://github.com/raspberrypi/firmware.git
```

The firmware repository supplies Raspberry Pi startup files, device trees, and overlays. It is separate from U-Boot source. Since `master` changes over time, the firmware commit ID should be recorded if exact reproduction is needed:

```bash
git -C ~/embedded/iomico_class/lecture_2/firmware rev-parse --short HEAD
git -C ~/embedded/iomico_class/lecture_2/firmware rev-parse --is-shallow-repository
```

The second command should report `true` for a shallow clone. My checkout reported short commit `65b6a5a`.

### Task 2.2 - Choose firmware files for the Pi 3

The Pi 3 boot folder uses these firmware-provided files:

- `bootcode.bin` - early boot stage used by Raspberry Pi 1, 2, and 3 models.
- `start.elf` - Raspberry Pi firmware for Pi 1/2/3 generation boards.
- `fixup.dat` - matching fixup data for that firmware; keep the `start.elf` and `fixup.dat` pair together.
- `bcm2710-rpi-3-b.dtb` - firmware device tree for the Raspberry Pi 3 Model B.
- `overlays/disable-bt.dtbo` - device-tree overlay used to disable Bluetooth and make the primary UART available on the GPIO serial pins.

For a Pi 4, the SD boot files use `start4.elf` with `fixup4.dat`; Pi 4 does not use the SD-card `bootcode.bin` in this setup. Firmware filenames differ because Raspberry Pi hardware generations use different startup firmware.

### Task 2.3 - Configure `config.txt`

The correct `config.txt` for this setup contains:

```ini
enable_uart=1
kernel=u-boot.bin
arm_64bit=1
dtoverlay=disable-bt
```

The Raspberry Pi firmware reads this file before U-Boot starts:

- `enable_uart=1` enables the UART serial interface.
- `kernel=u-boot.bin` tells the firmware to load `u-boot.bin` as the next program.
- `arm_64bit=1` selects 64-bit mode for this 64-bit-capable Pi 3 setup.
- `dtoverlay=disable-bt` applies the Bluetooth overlay so the UART pins can be used for the serial console. The file must be available at `overlays/disable-bt.dtbo`.

### Task 2.4 - Identify, partition, and format the SD card

At the time I prepared the card, `lsblk` showed the removable 29.8 GB card as `/dev/sdb`. I unmounted it, created an MS-DOS/MBR partition table with one FAT32 partition, and formatted the first partition:

```bash
sudo parted /dev/sdb --script mklabel msdos mkpart primary fat32 1MiB 100%
sudo mkfs.vfat -F 32 /dev/sdb1
```

`/dev/sdb` is the whole card; `/dev/sdb1` is its first partition. `mklabel msdos` creates the partition table, `mkpart` creates the partition, and `mkfs.vfat -F 32` creates a FAT32 filesystem on it.

**Warning:** formatting and creating a partition table erases data on the selected device. `/dev/sdb` was the card name at that time only. Device names can change after unplugging/reconnecting; check `lsblk -f` and confirm the removable device before any disk operation. I do not need to format the card again to copy or inspect files.

### Task 2.5 - Copy boot files to the SD card

I mounted the card's FAT32 partition at `/mnt/boot` and copied the Pi 3 firmware files, device tree, U-Boot binary, and configuration. The intended layout is:

```text
02-uboot/
  bcm2710-rpi-3-b.dtb
  bcm2837-rpi-3-b.dtb
  bootcode.bin
  config.txt
  fixup.dat
  start.elf
  u-boot.bin
  overlays/
    disable-bt.dtbo
  README.md
```

The SD-card boot partition needs `bootcode.bin`, `start.elf`, `fixup.dat`, `bcm2710-rpi-3-b.dtb`, `u-boot.bin`, `config.txt`, and `overlays/disable-bt.dtbo`. The U-Boot build DTB `bcm2837-rpi-3-b.dtb` and this README are collected as homework/build artifacts; they are not substitutes for the firmware DTB in the SD boot layout.

After copying, `sync` flushes pending writes, and `umount` cleanly detaches the filesystem:

```bash
sync
sudo umount /mnt/boot
```

An initial attempt to copy `disable-bt.dtbo` directly to the mounted card failed because the source file was not in the current working directory. I later obtained and copied the overlay. During final verification on 2026-12-18, `lsblk -f` showed the SD-card partition mounted at `/mnt/boot`; `cat /mnt/boot/config.txt` showed `dtoverlay=disable-bt`, and `ls -l /mnt/boot/overlays` showed `disable-bt.dtbo`. This confirms the mounted card contains the correct setting and overlay. The earlier staged spelling with a dot (`disable.bt`) was corrected to the hyphenated form.

### Task 2.6 - Boot and capture the serial output

I connected the CP2102 USB-to-TTL adapter to the Pi UART with crossed data lines and a shared ground:

```text
Adapter GND  -> Pi physical pin 6 (GND)
Adapter RXD  -> Pi physical pin 8 (GPIO14 / UART TXD)
Adapter TXD  -> Pi physical pin 10 (GPIO15 / UART RXD)
Adapter VCC  -> not connected
```

The Raspberry Pi is powered separately. I opened the serial console at 115200 baud with:

```bash
sudo screen /dev/ttyUSB0 115200
```

The Pi reached the `U-Boot>` prompt. I ran `version`, `printenv`, and `bdinfo`; U-Boot printed their results and accepted commands typed from the laptop. The `version` output reported U-Boot 2026.07, Bootlin GCC 15.3.0, and GNU Binutils 2.45.1. `printenv` identified the board as Raspberry Pi 3 Model B. This confirms U-Boot started and the serial connection works in both directions.

A sanitized excerpt of the observed boot/session output is:

```text
U-Boot 2026.07 (Dec 16 2026 - 13:24:59 +0530)
...
Card did not respond to voltage select! : -110
...
U-Boot> version
U-Boot 2026.07 (Dec 16 2026 - 13:24:59 +0530)
...
U-Boot> bdinfo
Build       = 64-bit
DRAM bank size = 0x000000003b400000
...
```

The serial-console screenshot included as `serial-output.png` shows U-Boot boot messages, the `version` output, and the final `U-Boot>` prompt. It does not show the board serial number or Ethernet MAC address.

## Extra experiment - Run U-Boot with QEMU

I built QEMU 11.0.3 for AArch64 system emulation and used it to run U-Boot with QEMU's Raspberry Pi 3 model:

```bash
../../qemu-11.0.3/qemu-install/usr/local/bin/qemu-system-aarch64 \
  -M raspi3b \
  -kernel u-boot.bin \
  -dtb ../../firmware/boot/bcm2710-rpi-3-b.dtb \
  -display none \
  -serial stdio \
  -monitor none
```

QEMU emulates a computer in software. This experiment was useful for trying U-Boot without the physical board. It also reached `U-Boot>`. Because I did not attach an SD-card image or working network to QEMU, U-Boot could not find a bootable operating-system image there. QEMU testing supplements, but does not replace, the real-board serial test.

## Understanding the startup warnings

The serial log includes SD and Ethernet errors before the U-Boot prompt:

- `Card did not respond to voltage select! : -110` means U-Boot did not complete communication with the SD card through the MMC/SD controller.
- `EFI boot manager: Cannot load any image` and `Boot failed` mean U-Boot's automatic search did not find a later operating-system image to load.
- `Waiting for Ethernet connection... unable to connect` means no working Ethernet link was available to U-Boot.
- No USB storage device was found during the shown scan.

These messages are separate from U-Boot startup. The board still started U-Boot and reached the prompt. The assignment's expected log is for a Pi 4 and itself includes boot-device errors before the prompt. My Pi 3 output has different board, memory, and peripheral details, which is expected. The success criterion is reaching the `U-Boot>` prompt over serial, not matching every Pi 4 line exactly.

U-Boot is not Linux. At the `U-Boot>` prompt, Linux commands such as `cd`, `ls`, or `ssh` are not available. SSH can only be used after a Linux operating system has booted and networking is configured.

## U-Boot commands explored

These commands report information and did not intentionally change persistent settings:

```text
version
printenv
bdinfo
mmc list
usb start
gpio status -a
```

- `version` prints the running U-Boot build and compiler/linker versions.
- `printenv` prints U-Boot's environment variables. Examples include `bootcmd=bootflow scan`, `boot_targets=mmc usb pxe dhcp`, `baudrate=115200`, and the board's DTB setting.
- `bdinfo` reports board information and U-Boot's memory layout. The displayed RAM bank size `0x3b400000` is 948 MiB. The output also shows U-Boot's relocation address, active video framebuffer, device-tree address, and reserved memory ranges.
- `mmc list` lists MMC/SD controllers. A listed controller does not prove that the card is readable.
- `usb start` asks U-Boot to initialize USB. The captured command alone did not show enough output to identify connected storage.
- `gpio status -a` displays GPIO direction/value or peripheral function. GPIO14 and GPIO15 showed `func`, consistent with UART use.

Avoid `saveenv`, memory-write commands, flash erase/write commands, and GPIO output commands while exploring: they can change settings, storage, memory, or hardware state.

## Submission checklist

The course README says to work on a separate branch on my fork, put deliverables in `02-uboot/`, tag the commit with `hw02-uboot`, and push both branch and tag. The grading process evaluates the commit referenced by that tag.

Before submission:

- [x] Verify the SD card contains the corrected `dtoverlay=disable-bt` setting and `overlays/disable-bt.dtbo`.
- [ ] Ensure the screenshot does not expose the board serial number or Ethernet MAC address.
- [ ] Check `git status`, confirm the intended branch and fork remote, then commit the work.
- [ ] Create the required `hw02-uboot` tag at the commit containing the completed deliverables.
- [ ] Push the branch and tag to my fork.
