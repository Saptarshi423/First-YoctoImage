# First-YoctoImage

First custom Yocto Project Linux image (`core-image-minimal`) built for a **Raspberry Pi 4 (64-bit)** on an **Ubuntu x86-64** host.

## Host vs. Target
- **Build Host:** Ubuntu 26.04 x86-64 (VirtualBox VM, 204 GB disk) — compiles the cross-toolchain, Linux kernel, bootloader, and root filesystem.
- **Target Board:** Raspberry Pi 4 Model B (`MACHINE = "raspberrypi4-64"`, `aarch64-poky-linux`, Cortex-A72) — boots and runs the generated `.wic` SD card image.

## Yocto Layers & Configuration
- `poky` (`scarthgap`) and `meta-raspberrypi` (`scarthgap`) provide the core build system, Poky distribution (`5.0.22`), and Raspberry Pi 4 BSP.
- `config/intro.conf` sets `MACHINE = "raspberrypi4-64"`, `IMAGE_FSTYPES = "wic.bz2 wic.bmap"`, `EXTRA_IMAGE_FEATURES = "debug-tweaks"`, and parallelism limits (`BB_NUMBER_THREADS = "2"`, `PARALLEL_MAKE = "-j 2"`).
- `config/sources.lock` locks the exact Git commit revisions used for this build.

## Rebuilding from Recorded Commits

    git clone https://git.yoctoproject.org/poky.git && git -C poky checkout 0096c7084e2bcfb9f136e827a7fe94920744ac6a
    git clone https://git.yoctoproject.org/meta-raspberrypi.git && git -C meta-raspberrypi checkout 018d44467c4f09eb63f8ea5e86e85d755250cf89
    source poky/oe-init-build-env build-rpi4
    bitbake-layers add-layer ../meta-raspberrypi
    cp ../First-YoctoImage/config/intro.conf conf/intro.conf
    printf "\nrequire conf/intro.conf\n" >> conf/local.conf
    bitbake core-image-minimal

## Real Issues Encountered & Resolved
1. **Ubuntu AppArmor user-namespace restriction & package rename:** Replaced `liblz4-tool` with `lz4` for newer Ubuntu, and set `kernel.apparmor_restrict_unprivileged_userns = 0` so BitBake could create user namespaces.
2. **Disk space exhaustion (`STOPTASKS` / `HALT` at 0.097 GB free):** Expanded `/dev/sda2` to 204 GB using `growpart` and `resize2fs`, enabled `INHERIT += "rm_work"`, and resumed the build cleanly.

## Build & Boot Evidence
- Layer listing: `evidence/layers.txt`
- Source revisions: `config/sources.lock`
- Build summary: `evidence/build-summary.txt`
- Image SHA-256 checksum: `evidence/image.sha256`
- Boot console notes: `evidence/boot-notes.txt`
- Raspberry Pi 4 boot photo: `evidence/boot.jpg`
