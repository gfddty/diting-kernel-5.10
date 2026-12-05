# v4 · 带 MGLRU 的 5.10 GKI 内核（BakaSU + SUSFS）

> 目标：按你的要求，查别的 5.10 项目怎么加 MGLRU，并把它加到我们的内核里。
> 构建：GitHub Actions [run 47490024888](https://github.com/gfddty/GKI_KernelSU_SUSFS/actions/runs/47490024888)，18 分钟 **success**。

## 研究结论（谁在 5.10 上加了 MGLRU、怎么加）
- **AOSP 官方 android12-5.10 完全没有 MGLRU**（我核对了 5.10.276 的 `mm/vmscan.c`：`lru_gen` 0 处，Kconfig 无 `LRU_GEN`）。所以「打个小补丁」不可能。
- 真在 5.10 上加过 MGLRU 的：**`kerneltoast/simple_lmk` 分支 `linux-5.10`（5.10.168，Android GKI 树）**——`gki_defconfig` 里 `CONFIG_LRU_GEN=y`，`mm/vmscan.c` 含完整 `lru_gen` 实现（把 Yu Zhao 的 multi-gen LRU v5 回移到 5.10）。另有 `zY2384/...sm8450_mglru`(5.10.66)、`IsHacker-kernel/...blossom`(4.19.325) 佐证。
- 做法：这套 MGLRU 是**整段回移到 mm/（尤以 vmscan.c）+ 开 CONFIG_LRU_GEN**，不是单点开关。

## v4 怎么做的
直接把内核源码换成 **simple_lmk 的 `linux-5.10`（自带 MGLRU）**，再叠 BakaSU + SUSFS + BBRv3 + HZ300 + 关闭调试插桩（复用 AOSP 5.10 的构建配置与 clang r416183b 保证 toolchain/CFI 可用）。过程中修了一串旧树在新 runner 上的构建问题（build.config 工具链路径、binutils/ld、glibc `__isoc23`、abi 列表占位等），最终编过。

## 校验（从 v4 的 Image 提取 .config 实测）
| 项 | 值 |
|---|---|
| 内核版本 | **5.10.168-android12**（simple_lmk MGLRU 基线；同 5.10 KMI，vendor 模块兼容） |
| 编译器 | clang 12.0.5 r416183b（CFI_CLANG=y，ThinLTO） |
| **MGLRU** | **`CONFIG_LRU_GEN=y`** ✅（MGLRU 已编进内核） |
| 另注 | `CONFIG_LRU_GEN_ENABLED` 未设 → 默认开机未自动启用；刷后可 `echo y > /sys/kernel/mm/lru_gen/enabled` 开启（或我出 v4b 把它设成默认开） |
| BBRv3 | `CONFIG_TCP_CONG_BBR3=y`，默认 `bbr3`（日志确认补丁已应用） |
| HZ | 300 |
| 调试插桩 | UBSAN / KASAN / KFENCE / DEBUG_LIST / SCHED_DEBUG / SCHEDSTATS / INIT_ON_ALLOC 全 **n** |
| ZRAM | `ZRAM=y` `ZSMALLOC=y` |
| BakaSU + SUSFS | `CONFIG_KSU=y` `CONFIG_KSU_SUSFS=y` |

## 刷机包
- **`BakaSU-MGLRU-v4-GKI-5.10.168-AnyKernel3.zip`**（19.77 MB，AnyKernel3，`block=boot`）
- SHA256：`DF256D618C11DA4C8EACDAC31533ADF7720D62318E4EB929E181ED42547A21E5`
- （完整构建产物里还有 boot.img / boot-gz / boot-lz4 可用 fastboot）

## 刷机（务必备份 boot）
1. 备份原厂 boot（及 vendor_boot/dtbo）；
2. recovery 刷 `BakaSU-MGLRU-v4-GKI-5.10.168-AnyKernel3.zip`；或 fastboot 刷 boot.img；
3. 重启进 BakaSU 管理器验证 root/SUSFS；
4. 想立刻用上 MGLRU：`su -c 'echo y > /sys/kernel/mm/lru_gen/enabled'`，`cat /sys/kernel/mm/lru_gen/enabled` 查看。

## 取舍说明（如实）
- v4 内核基线下调到 **5.10.168**（因为只有这条 5.10 树真带 MGLRU）；你原来的 v3 是 **5.10.276 但无 MGLRU**。两者都在 `diting-kernel/out/`，按需选。
- v4 同时保留了 v2/v3 的优化：BBRv3、HZ300、关调试插桩、zram、BakaSU+SUSFS。

---
_证据：`out/v4ak/config.txt`（v4 完整 .config，含 CONFIG_LRU_GEN=y）、`out/v4llogs/`（构建日志）。_
