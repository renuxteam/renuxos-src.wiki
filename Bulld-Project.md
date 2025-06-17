## 🖥 `Build RenuxOS in AMD64 (ask x86_64, x64, intel64)` 🖥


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
qemu-system-x86_64 -cdrom renuxos.iso
```
##### 💾 Or in USB Stick/External HDD 💾
```bash
dd if=renuxos.iso of=/path/to/USB/External/HDD
```