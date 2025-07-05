# 🛠️ Building and Running RenuxOS (x86/i386)

This guide provides step-by-step instructions to compile RenuxOS for the 32-bit x86 architecture, create a bootable `.iso` file, and run it.

## 1. Prerequisites

Before you begin, make sure you have the following software installed on your system:

*   **Git:** For cloning the repository.
*   **Zig Compiler:** (master/nightly branch).
*   **QEMU:** For running the OS in an emulator (`qemu-system-i386`).
*   **GRUB Utilities:** Specifically `grub-mkrescue` for creating the bootable ISO.

<details>
<summary><b>▶️ Example Installation on Debian/Ubuntu</b></summary>

```bash
sudo apt update
sudo apt install git qemu-system-x86 grub-pc-bin build-essential
# Note: You still need to install Zig manually from the official website.
```

</details>

---

## 2. Build Instructions

Follow these steps in your terminal.

#### Step 1: Clone the Repository
First, download the source code and navigate into the project directory.
```bash
git clone https://github.com/renuxteam/renuxos-src.git
cd renuxos-src
```

#### Step 2: Compile the Kernel
Use the Zig build system to compile the kernel. The `-j$(nproc)` flag tells Zig to use all available CPU cores, which can significantly speed up compilation on Linux systems.

```bash
# On Linux (recommended for speed)
zig build -j$(nproc)

# On other systems (or if nproc fails)
zig build
```

#### Step 3: Create the Bootable ISO
The repository includes a helper script to package the compiled kernel into a bootable `renuxos.iso` file using GRUB.

First, make the script executable, then run it.
```bash
chmod +x tools/make_iso.sh
./tools/make_iso.sh
```
If successful, you will now have a `renuxos.iso` file in the root of the project directory.

---

## 3. Running RenuxOS

You have two main options for running your newly built OS.

### Option A: Testing with QEMU (Safe & Recommended)

The easiest and safest way to test RenuxOS is with the QEMU emulator. This command boots the `.iso` file in a virtual machine.
```bash
qemu-system-i386 -cdrom renuxos.iso
```

### Option B: Running on a Real USB Drive

You can write the `renuxos.iso` to a USB stick or external drive to boot it on physical hardware.

>[!CAUTION]
> The `dd` command is a powerful tool that will **COMPLETELY AND IRREVERSIBLY WIPE ALL DATA** on the target device (`of=/dev/sdX`).
>
> -   **Triple-check your device path** before running the command. Use tools like `lsblk` or `fdisk -l` to be 100% sure.
> -   Writing to the wrong device (like your main hard drive) will destroy your operating system and personal files.
> -   **Proceed with extreme caution.**

```bash
# Example: Replace /dev/sdX with your actual USB device path
sudo dd if=renuxos.iso of=/dev/sdX bs=4M status=progress conv=fdatasync
```
After the command completes, you can boot your computer from the USB drive.