# RenuxOS Build Documentation

## Overview

This document describes the standard build process for RenuxOS using the repository's Makefile. The build flow (kernel compilation, ISO creation, and running in a virtualized environment) remains unchanged — the principal difference is that the **default compiler** for the project is set to **`zig cc`**. This choice simplifies cross-compilation and reduces the need for heavy host toolchains.

>[!NOTE]
> From now on the main compiler of the operating system will be **`zig cc`** but you can install **`clang`** for exotic targets


---

## Prerequisites

### Essential tools

* **Zig** (we use the `zig cc` wrapper as the compiler)
* **lld** (linker — `zig ld.lld` typically invokes `lld` internally)
* **Git**
* **xorriso** (ISO image creation)
* **QEMU** (virtualization)
* **Limine** (bootloader)

### Installation (Ubuntu / Debian)

```bash
sudo apt update
sudo apt install build-essential git xorriso qemu-system-x86 limine lld
# Zig can be installed from distro packages or official releases. Example (if available):
sudo apt install zig
```

If your distribution does not ship a recent Zig package, download an official Zig release from the project website and extract it to a location on your PATH.

### Installation (Arch Linux)

```bash
sudo pacman -Syu
sudo pacman -S base-devel git xorriso qemu limine lld zig
```

> The `zig cc` wrapper reduces the need to create or install separate cross-compilation toolchains — it already provides target-aware compilation and resolves headers for common targets.

---

## Usage — Primary Commands

> The workflow and targets are unchanged. Use `make` as before. The Makefile is configured to use `zig cc` by default.

### Build the Renux operating system 

```bash
make
```

### Create a bootable ISO

```bash
make iso
```

This target will:

1. Clone or use the Limine bootloader installation if not present.
2. Prepare the ISO directory structure.
3. Copy kernel, Limine files and other assets into the ISO tree.
4. Generate a bootable image (`renuxos.iso`).

### Run the system in QEMU

```bash
make run
```

Launches QEMU with recommended options (KVM if available, 2 virtual CPUs, serial output attached to the terminal).

### Clean build artifacts

```bash
make clean
```

Removes object files, temporary output and generated artifacts.

---

## Partial builds

To build specific components independently:

* Build only the kernel:

```bash
make -C kernel
```

* Build only the drivers:

```bash
make -C drivers
```

* Example step-by-step workflow:

```bash
make -C kernel
make -C drivers
make iso
make run
```

## Workflow recommendation

* Use `zig cc` as the default for day-to-day development and cross-target testing — it keeps the toolchain small and the workflow simple.
* For deep performance profiling or sanitizer-assisted debugging (`ASAN`, `UBSAN`) consider building specific modules with `clang` or a full LLVM toolchain as needed.

---
