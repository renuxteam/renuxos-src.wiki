# RenuxOS Build Documentation

## Overview
This document describes the build process for RenuxOS, a custom operating system, using the provided Makefile.  
The process includes kernel compilation, creating a bootable ISO image, and running in a virtualized environment.

---

## Prerequisites

### Essential Tools
- **Clang** (C compiler)
- **lld** (LLVM Linker)
- **Git**
- **Xorriso** (for ISO creation)
- **QEMU** (for virtualization)

### Ubuntu/Debian Installation
```bash
sudo apt update
sudo apt install build-essential git clang xorriso qemu-system-x86 limine llvm
```
Arch Linux Installation
```bash
sudo pacman -S base-devel git xorriso qemu-desktop limine clang lld llvm
```
---

# Main Commands

## Build Kernel
```bash
make
```
Compiles the kernel and generates the kernel.elf file.


---

## Create ISO Image
```bash
make iso
```
This command:

1. Clones the Limine bootloader (if not already present)


2. Prepares the ISO directory structure


3. Copies required files


4. Creates a bootable ISO image (renuxos.iso)




---

## Run in QEMU
```bash
make run
```
Starts the system in QEMU with:

KVM acceleration (if available)

2 CPUs

Serial output to terminal



---

Clean Project
```bash
make clean
```
Removes all generated files from the build process.


---

# Advanced: Partial Builds

You can also build specific components separately:

- Compile only the kernel:
```bash
make -C kernel
```
Compile only drivers:
```bash
make -C drivers
```
Or combine them step by step:
```bash
make -C kernel
make -C drivers
make iso
make run
```