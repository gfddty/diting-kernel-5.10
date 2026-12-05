# v-KMI 修复版内核（针对「无限重启」）

## 为什么之前全失败
前几版都基于 **AOSP android12-5.10 的通用 GKI 骨架**，其中 `android/abi_gki_aarch64` 等 KMI 符号表**是空的或不完整**，`CONFIG_MODVERSIONS` 只认「已注册 KMI」中的符号。你机器上的 421 个厂商 `.ko`（vermagic `5.10.160-gki-…`）依赖的符号不在里面 → `Unknown symbol` / CRC 不符 → vendor 模块加载失败 → 挂不上 super/vendor → init panic → 无限重启。

`safe_mode` 那版只是去掉了激进选项，但**符号表还是空的**，所以照样开不了机。

## 这版改了什么（关键）
改用一个**已注册完整 KMI 符号表**的 android12-5.10 源码树构建：
- 源码：`Star-ZER0/android_gki_kernel_5.10_common` @ `android12-5.10-2026-04_r1`（**5.10.252**）
- 该树带完整 `android/abi_gki_aarch64*`（含 `_oplus`/`_mtk` 等厂商专用符号表，`abi_gki_aarch64` + 12.8MB `abi_gki_aarch64.xml`）
- **`CONFIG_MODVERSIONS=y` + `CONFIG_TRIM_UNUSED_KSYMS` 关闭**（不裁符号）
- **HZ=250**（标准 GKI 节拍，编译前强制设置，实测 `CONFIG_HZ=250`）
- 打开启动必需项：`DEVTMPFS=y` `SYSVIPC=y` `POSIX_MQUEUE=y` `PID_NS=y` `BPF_STREAM_PARSER=y`
- `CFI_CLANG=y` + ThinLTO（与 GKI 一致）
- 保留 BakaSU + SUSFS
- **不加**任何激进配置（BBG/zram/HZ300/THP always/低层补丁全关）

## 刷机包
- `BakaSU-KMI-5.10.252-HZ250-AnyKernel3.zip`（22.1 MB）
- SHA256：`45ACFE0E2809A7A2B0FA896F7490E76AA86DCACD1B9EE439CFE7E027D9A8080C`

## 预期与判断
这版用的是**社区已在 diting（你这款）上实测能开机**的源码树（Star-ZER0 的 releases 明确支持 K50 Ultra / 12T Pro），且刻意保持 HZ=250、不裁符号。**先验证能否开机**：
- 能开机 → 说明是符号表/裁符号问题，之后我再逐项加优化。
- 仍重启 → 那就不是 KMI 层面能解决的，需要**同源构建**：用你原厂/phantom 的 `.config` + 对应源码树（给我 `boot.img` 或其 config），我出同源版。

## 救砖（保底）
- 备份：`/sdcard/DSH-Go/boot_a.img`
- `fastboot flash boot boot_a.img` 或 `dd if=/sdcard/DSH-Go/boot_a.img of=/dev/block/by-name/boot_a bs=1M`

---
_构建：run 47562353555（25 分钟，0 error / 0 warning）_
