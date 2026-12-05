# 优化版 GKI 内核 v3（在 v2 基础上继续叠加）· 交付

> 构建：GitHub Actions [run 47441043957](https://github.com/gfddty/GKI_KernelSU_SUSFS/actions/runs/47441043957)，16 分钟全绿。

## 刷机包（v3）

- **`BakaSU-opt-v3-GKI-5.10.276-AnyKernel3.zip`**（19.4 MB）— AnyKernel3，`block=boot`
- `BakaSU-opt-v3-GKI-5.10.276-boot.img`（64 MB）— fastboot 备选
- SHA256(AnyKernel3)：`6B6D4DB5509C3111EAAC337F68C587435C89FCA102A0FA0CBE6EB2F2CB6AE56E`

## v3 相比 v2 新增了什么

### 1) 应用了 9 个通用性能补丁（GKID-Kernels，逐条 dry-run 干净才打）
日志实测 `GKID patches applied=9 skipped=2`：
- ✅ 0004 `lib/string` optimized memset/memmove（大块内存操作更快）
- ✅ 0006 fs 降低 cache 压力
- ✅ 0007 arm64 内存工具优化
- ✅ 0009 alarmtimer 减少唤醒（省电）
- ✅ 0010 int_sqrt 提速
- ✅ 0020 sched/fair 关 CACHE_HOT_BUDDY（利用 DynamIQ）
- ✅ 0021 ext4 commit 调大（减少写放大）
- ✅ 0022 net sock 增大默认 SK_MEM_PACKETS
- ✅ 0024 printk 降噪
- ⏭ 0008（arm64 memcmp）、0017（clear_page 16B 对齐）在 5.10.276 上上下文漂移，自动跳过（未强行改，安全）

### 2) 开启 BBG 基带守卫
日志：`BBG was enabled! version 48d9fdea`（vc-teahouse/Baseband-guard），配置 `CONFIG_BBG=y`。

## 关于 MGLRU（重要）
**没上**——我从内核 `.config` 确认这份 **android12-5.10 GKI 根本没有 `CONFIG_LRU_GEN`**，官方没把 MGLRU backport 到 5.10。硬加等于移植整套 MGLRU（数千行），风险极高，故放弃，改用上面的通用性能补丁替代。

## 关键配置核对（从 v3 Image 提取 .config）
| 项 | 值 |
|---|---|
| 内核 / 编译器 | 5.10.276-android12 · clang 12.0.5 r416183b（CFI=y，ThinLTO） |
| BBRv3 | `TCP_CONG_BBR3=y`，默认 `bbr3` |
| HZ | **300** |
| 调试插桩 | UBSAN / KASAN / KFENCE / DEBUG_LIST / SCHED_DEBUG / SCHEDSTATS / INIT_ON_ALLOC 全 **n** |
| ZRAM | `ZRAM=y` `ZSMALLOC=y` |
| BBG 基带守卫 | `CONFIG_BBG=y` |
| BakaSU + SUSFS | 全套 y |

## 刷机（务必备份 boot）
1. 备份原厂 boot（及 vendor_boot/dtbo）；
2. recovery 刷 `BakaSU-opt-v3-GKI-5.10.276-AnyKernel3.zip`；或 `fastboot flash boot BakaSU-opt-v3-GKI-5.10.276-boot.img`；
3. 重启进 BakaSU 管理器验证 root / SUSFS；`cat /proc/sys/net/ipv4/tcp_congestion_control` 应为 `bbr3`。

> 5.10.269→276 同 KMI，vendor 模块通用；仍建议先备份 boot。
> v1/v2/v3 都在 `diting-kernel/out/`，可对比回退。

---
_证据：`out/ak/config.txt`（v3 完整 .config）、`out/v3logs/`（构建日志，含 GKID/BBG 行）。_
