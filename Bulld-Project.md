# RenuxOS Build Documentation

## Overview
This document describes the build process for RenuxOS, a custom operating system, using the provided Makefile. The process includes kernel compilation, creating a bootable ISO image, and running in a virtualized environment.

## Prerequisites
Before beginning, ensure you have the following dependencies installed:

### Essential Tools
- **GCC/Clang** (C compiler)
- **LD** (GNU Linker)
- **Git**
- **Xorriso** (for ISO creation)
- **QEMU** (for virtualization)

### Zig Compiler Installation
RenuxOS requires the Zig programming language (development version). Download and install it from:

**Official Zig Website:** https://ziglang.org/download/

Download the appropriate development version for your system and add it to your PATH.

### Ubuntu/Debian Installation
```bash
sudo apt update
sudo apt install build-essential git xorriso qemu-system-x86
```

Arch Linux Installation

```bash
sudo pacman -S base-devel git xorriso qemu-desktop
```

Main Commands

Build Project

```bash
make build
```

This command compiles the kernel and generates the kernel.elf file.

Create ISO Image

```bash
make iso
```

This command:

1. Clones the Limine bootloader
2. Prepares the ISO directory structure
3. Copies required files
4. Creates a bootable ISO image (renuxos.iso)

Run in QEMU

```bash
make run
```

Starts the system in QEMU with:

· KVM acceleration (if available)
· 2 CPUs
· Serial output to terminal

Clean Project

```bash
make clean
```

Removes all generated files from the build process.

## Hard Mode: Manual Build Without Make

1. Compile Kernel Components

```bash
# Create build directory
mkdir -p obj

# Compile Zig kernel
cd kernel && zig build && cd ..

# Compile framebuffer driver
gcc -ffreestanding -fno-stack-protector -fno-PIC -m64 -march=x86-64 \
    -mabi=sysv -mno-80387 -mno-mmx -mno-sse -mno-sse2 -mno-red-zone \
    -Wall -Wextra -c drivers/video/framebuffer/framebuffer.c \
    -Idrivers/video/framebuffer/include -o obj/framebuffer.o

# Compile limine request
gcc -ffreestanding -fno-stack-protector -fno-PIC -m64 -march=x86-64 \
    -mabi=sysv -mno-80387 -mno-mmx -mno-sse -mno-sse2 -mno-red-zone \
    -Wall -Wextra -c boot/x86_64/limine_request.c -o obj/limine_request.o
```

2. Link Kernel

```bash
ld -T linker/linker.ld -nostdlib -static -z max-page-size=0x1000 \
    obj/kernel.o obj/framebuffer.o obj/limine_request.o -o kernel.elf
```

3. Create ISO Image

```bash
# Clone Limine
git clone --branch v9.x-binary --depth 1 \
    https://codeberg.org/Limine/Limine.git /tmp/limine

# Prepare directory structure
mkdir -p /tmp/renuxos_iso/EFI/BOOT
mkdir -p /tmp/renuxos_iso/boot

# Copy Limine files
cp -f /tmp/limine/BOOTX64.EFI /tmp/limine/limine-*-cd.bin \
    /tmp/limine/limine-bios.sys /tmp/renuxos_iso/
mv /tmp/renuxos_iso/BOOTX64.EFI /tmp/renuxos_iso/EFI/BOOT/

# Copy configuration and kernel
cp boot/x86_64/limine.conf /tmp/renuxos_iso/boot/
cp kernel.elf /tmp/renuxos_iso/boot/

# Create ISO
xorriso -as mkisofs -b limine-bios-cd.bin \
    -no-emul-boot -boot-load-size 4 -boot-info-table \
    --efi-boot limine-uefi-cd.bin -efi-boot-part \
    --efi-boot-image --protective-msdos-label \
    /tmp/renuxos_iso -o renuxos.iso

# Install Limine (using GCC instead of Zig)
gcc /tmp/limine/limine.c -o /tmp/limine/limine
/tmp/limine/limine bios-install renuxos.iso
```

4. Run in QEMU

```bash
qemu-system-x86_64 -cdrom renuxos.iso -smp 2 -cpu host \
    --enable-kvm -serial stdio
```

Custom Configuration

Environment Variables

You can override default tools by setting environment variables:

```bash
CC=clang LD=lld make build
```

Modifying Compilation Flags

Edit variables in the Makefile to adjust:

· CFLAGS: Compilation options
· LDFLAGS: Linking options
· TARGET: Kernel output name
· ISO: ISO image name

Troubleshooting

Common Issues

1. Zig not found
   · Download and install Zig from https://ziglang.org/download/
   · Add Zig to your PATH environment variable
2. Limine download fails
   · Check internet connection
   · Run make clean and try again
3. Permission issues
   · Ensure write permissions in /tmp directories

Debugging

Run with verbose output for debugging:

```bash
make --debug=v build
```

Or execute each step manually to identify the error.

Next Steps

1. Add new drivers in the drivers/ folder
2. Modify limine.conf to adjust boot configurations
3. Extend the Zig kernel with new functionality
4. Customize the linker script to adjust memory layout

References

· Limine Bootloader
· Zig Language
· QEMU Documentation

This documentation will be updated as the project evolves. Consult the Makefile for specific implementation details.