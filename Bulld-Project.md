# 🛠️ Building and Running RenuxOS (x86/i386)

This guide provides step-by-step instructions to compile RenuxOS for the 32-bit x86 architecture, create a bootable `.iso` file, and run it.

## 1. Prerequisites

Before you begin, make sure you have the following software installed on your system:

*  **Git:** For cloning the repository.
*  **Zig Compiler:** (master/nightly branch).
*  **QEMU:** For running the OS in an emulator (`qemu-system-i386`).
*  **GRUB Utilities:** Specifically `grub-mkrescue` for creating the bootable ISO.
*  **Make** — used to invoke build scripts with defined targets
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

#### 2. Build and ISO Creation
Inside the project directory, use these Make targets:

| Command  | Description  |
| :------- | :---------   |
|`make build` | Compiles the kernel using Zig |
|`make iso` | Packages the compiled kernel into an ISO |

#### Step 3: Create the Bootable ISO

If successful, you will now have a `renuxos.iso` file in the root of the project directory.

---

## 3. Running RenuxOS

You have two main options for running your newly built OS.

### Option A: Testing with QEMU (Safe & Recommended)

```bash
make run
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
make iso # generate renuxos.iso
```

```bash
# Example: Replace /dev/sdX with your actual USB device path
sudo dd if=renuxos.iso of=/dev/sdX bs=4M status=progress conv=fdatasync
```
After the command completes, you can boot your computer from the USB drive.