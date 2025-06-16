## 🖥 `Build RenuxOS in i386 (ask x32, x86, intel32)` 🖥
> [!NOTE]
**The kernel currently runs in 32-bit to facilitate initial development and ensure broad compatibility.
64-bit support is planned and will be implemented soon, aiming to improve performance and take advantage of modern hardware resources.
Contributions and testing are welcome to accelerate this evolution!**


#### 📁 Clone the project and enter the directory 📁
```bash
git clone https://github.com/renuxteam/renuxos-src.git
cd renuxos-src
```
#### 🛠 Build this OS using `zig build` 🛠
```bash
zig build -j$(nproc)
```

#### 🔨 Make the `renuxos.iso` file 🔨
```bash
chmod +x tools/make_iso.sh
./tools/make_iso.sh
```
#### 💻 Run OS in `qemu` 💻
```bash
qemu-system-i386 -cdrom renuxos.iso
```
##### 💾 Or in USB Stick/External HDD 💾
```bash
dd if=renuxos.iso of=/path/to/USB/External/HDD
```