<!-- nav-links -->
> 📦 相关项目：**本仓库 = 红米 K50 Ultra（diting）· GKI 5.10 内核** ｜ 另一个：[OPPO K9 Pro 5G（mt6893）· 4.19 内核 →](https://github.com/gfddty/k9pro-419-kernel)

# 红米 K50 Ultra（diting）GKI 5.10 内核构建项目

为 **红米 K50 Ultra / 小米 12T Pro（codename `diting`，SM8475，Android 12 / 内核 5.10 GKI）** 制作的自定义内核：**BakaSU + SUSFS + 全套性能优化**，用 GitHub Actions 云端编译，产物为 AnyKernel3 刷机包。

## 最终内核（v-final）
- 版本：**5.10.276-android12**（5.10 上游最终版）
- 编译器：clang 12.0.5 r416183b（`CFI_CLANG=y`、ThinLTO，与 GKI vendor 模块兼容）
- Root/隐藏：**BakaSU（KernelSU 系，Built-in）+ SUSFS 全套**
- 优化（均有 `.config` 实测）：
  - `HZ=300`（降低输入延迟）
  - **BBRv3**（`TCP_CONG_BBR3=y`，默认拥塞 `bbr3`）+ fq/fq_codel/cake
  - ZRAM + ZSMALLOC + LZ4/LZ4HC/ZSTD（默认压缩 `lz4kd`）
  - **KSM**（`CONFIG_KSM=y`）、**THP**（MADVISE）
  - IPSet 全家桶、TPROXY/TTL、WireGuard、CIFS
  - BBG 基带守卫（`CONFIG_BBG=y`）
  - 关闭调试插桩：UBSAN / KASAN / KFENCE / DEBUG_LIST / SCHED_DEBUG / SCHEDSTATS / INIT_ON_ALLOC
  - GKID 通用性能补丁（lib/string、arm64 mem、sched、ext4、net、printk 等 9 项）
- 构建质量：**0 error、0 warning**（见 `docs/编译复核报告-5.10.276-KSM.md`）

> 刷机包：见本仓库 **Releases**（`BakaSU-latest-GKI-5.10.276-KSM-clean-AnyKernel3.zip`）。

## 刷机
1. **先备份原厂 boot**（及 vendor_boot / dtbo），留好回滚。
2. 用 TWRP 或 BakaSU/KernelSU 管理器刷 `...-AnyKernel3.zip`（AnyKernel3，`block=boot`）。
3. 重启进 BakaSU 管理器验证 root / SUSFS；`cat /proc/sys/net/ipv4/tcp_congestion_control` 应为 `bbr3`。
4. （可选）KSM 手动启用：`su -c 'echo 1 > /sys/kernel/mm/ksm/run'`。

## 构建方式（GitHub Actions）
本仓库 `workflow-reference/` 是实际使用的可复现工作流（来自 GKI_KernelSU_SUSFS 流水线，含本项目所需改动）：
- `build.yml`：完整构建流程（同步源码、打 BakaSU/SUSFS/BBRv3/GKID 补丁、配置优化、编译、打包）
- `kernel-custom.yml`：入口工作流（选择 5.10 / BakaSU / 自定义补丁开关）
- `fix_stat.py`：修复 SUSFS 在 5.10.276 上 `fs/stat.c` 上下文漂移（vfs_statx 钩子重建）
- 关键改动说明见 `workflow-reference/README.md`

## 目录
- `docs/`：交付说明、编译复核报告、5.10 坑点、MGLRU 可行性、管理器模块调研、base 降级分析、优化建议
- `config/optimize-gki.fragment`：可直接 merge 的优化配置片段
- `workflow-reference/`：可复现的 CI 工作流与修复脚本

## 版本与 Releases

| 版本 | 刷机包(Release 附件) | 内容 |
|---|---|---|
| **v1.1** | `BakaSU-latest-GKI-5.10.276-KSM-extra-AnyKernel3.zip` | v1.0 + 11 个 WildKernels 通用补丁（tcp_nodelay / clear_page 对齐 / file 结构对齐 / CPU 扫描顺序 / s2idle / PCI PME / IRQ 降噪 / freeze 超时 / f2fs 等） |
| v1.0 | `BakaSU-latest-GKI-5.10.276-KSM-clean-AnyKernel3.zip` | 5.10.276 + BakaSU + SUSFS + BBRv3 + HZ300 + ZRAM(lz4kd) + KSM + THP + BBG + GKID 补丁，0 error/0 warning |

下载：<https://github.com/gfddty/diting-kernel-5.10/releases>

## 说明与免责
- 自定义内核有刷机风险，务必先备份 boot、确认能进 fastboot/有救砖包。
- 5.10 已 EOL；本内核 5.10.276 为最终版，之后无上游安全更新（详见 `docs/5.10坑点与base降级分析.md`）。
- 仅供本人设备（diting / 22081212C）自用研究。
