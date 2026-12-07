# First-YoctoImage

First custom Yocto Project Linux image (`core-image-minimal`) built for a **Raspberry Pi 4 (64-bit)** on an **Ubuntu x86-64** host.

## Host vs. Target
- **Build Host:** Ubuntu 22.04 x86-64 (instructor-recommended host; built on an Ubuntu VirtualBox VM) — cross-compiles the toolchain, Linux kernel, bootloader, and root filesystem.
- **Target Board:** Raspberry Pi 4 Model B (`MACHINE = "raspberrypi4-64"`, `aarch64-poky-linux`, Cortex-A72) — boots and runs the generated `.wic` SD card image.

## How Yocto Works (Poky, Recipes, BitBake & Layers)
- **Poky:** Provides the starting reference build system and distribution (`5.0.22`, `scarthgap`).
- **Recipes (`.bb`):** Describe each piece of software—where to fetch its source, how to configure and compile it, and how to package it.
- **BitBake:** The task execution engine that parses recipes, resolves dependencies, and runs tasks (`do_fetch`, `do_compile`, `do_package`, `do_image_wic`) to assemble the bootable image.
- **Layers & Config:** `meta-raspberrypi` (`scarthgap`) adds the Raspberry Pi 4 BSP; `config/intro.conf` sets `MACHINE = "raspberrypi4-64"`, `IMAGE_FSTYPES = "wic.bz2 wic.bmap"`, `EXTRA_IMAGE_FEATURES = "debug-tweaks"`, `BB_NUMBER_THREADS = "2"`, and `PARALLEL_MAKE = "-j 2"`; `config/sources.lock` locks the exact Git commit revisions.

## Rebuilding from Recorded Commits

    git clone https://github.com/Saptarshi423/First-YoctoImage.git
    cd First-YoctoImage
    git clone -b scarthgap https://git.yoctoproject.org/poky.git workspace/poky
    git -C workspace/poky checkout 0096c7084e2bcfb9f136e827a7fe94920744ac6a
    git clone -b scarthgap https://git.yoctoproject.org/meta-raspberrypi.git workspace/meta-raspberrypi
    git -C workspace/meta-raspberrypi checkout 018d44467c4f09eb63f8ea5e86e85d755250cf89
    source workspace/poky/oe-init-build-env workspace/build
    bitbake-layers add-layer ../meta-raspberrypi
    cd ../..
    cp config/intro.conf workspace/build/conf/intro.conf
    printf "\nrequire conf/intro.conf\n" >> workspace/build/conf/local.conf
    source workspace/poky/oe-init-build-env workspace/build
    bitbake core-image-minimal
    cd ../..
    mkdir -p output
    bzip2 -dc workspace/build/tmp/deploy/images/raspberrypi4-64/core-image-minimal-raspberrypi4-64.rootfs.wic.bz2 > output/pi4-intro.img

## Issue Encountered
- **Disk space exhaustion (`STOPTASKS` / `HALT` at 0.097 GB free):** During the initial `bitbake core-image-minimal` run, the VirtualBox disk (`/dev/sda2`) ran out of space. Expanding the partition to 204 GB with `growpart` and `resize2fs`, plus adding `INHERIT += "rm_work"`, allowed the build to resume and complete cleanly.

## Reflection
A successful `bitbake` build on the Ubuntu x86-64 host only proves that cross-compilation, packaging, and `.wic` image assembly succeeded—it does **not** prove that the Raspberry Pi 4 actually boots. Booting on real hardware is required to verify that the Raspberry Pi firmware/bootloader, device tree (`bcm2711-rpi-4-b.dtb`), `aarch64` kernel, root filesystem mount, and target interfaces (Ethernet and Dropbear SSH) initialize and reach a working `root@raspberrypi4-64` shell.

## Build & Boot Evidence
- Layer listing: `evidence/layers.txt`
- Source revisions: `config/sources.lock`
- Build summary: `evidence/build-summary.txt`


<img width="1152" height="811" alt="boot" src="https://github.com/user-attachments/assets/e4c00a9e-d5b1-4add-8f39-351133771e53" />
- Image SHA-256 checksum: `evidence/image.sha256`
- Boot console notes: `evidence/boot-notes.txt`

[evidence/boot.jpg]
