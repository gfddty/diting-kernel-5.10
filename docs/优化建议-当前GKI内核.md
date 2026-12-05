# 你现在这版内核 · 可优化点分析

> 分析对象：`PHTM_GKIBAKASUSUSFS5.10.269andr.zip`（你正在用的内核）
> 方法：解开 zip → 取 `Image.gz` → gunzip 得 `Image`（41.5 MB）→ 从 Image 里提取内嵌 `.config`（IKCONFIG，6852 行）+ 版本字符串。全部基于真实构建产物，不是猜。

## 一、这版到底是什么

| 项 | 实际值 |
|---|---|
| 内核版本 | **5.10.269-android12-phantom-gki** |
| 构建者 | `PhantomBuilder@PhantomBuilder`，clang **12.0.5**（Android r416183b），构建时间 2026-…-… 07:42 UTC |
| 形态 | **GKI**（android12-5.10 通用内核镜像 `Image.gz`），AnyKernel3 刷 boot；vendor 模块（显示/相机等 techpack）在 vendor_dlkm，另行加载 |
| Root | BakaSU（KernelSU 系，Work mode: Built-in） |
| 隐藏 | SUSFS 全家桶已开（SUS_PATH / SUS_MOUNT / SUS_KSTAT / SPOOF_UNAME / OPEN_REDIRECT / SUS_MAP / HIDE_SYMBOLS / SPOOF_CMDLINE） |
| 调度/网络/IO | HZ=250、PREEMPT=y、schedutil；BBR 默认 + fq/fq_codel/cake；BFQ+KYBER；TPROXY/TTL；WireGuard —— **这些已经很好** |

配置概览：5448 个有效项，`=y` 1934 个，`=m` 0 个（纯 Image，模块另算）。

## 二、最值得动的：这版把一堆「调试/插桩」开进了日常内核

这些是**性能杀手**（尤其前 4 个），几乎可以确定不是你要的日常内核配置：

| 配置 | 当前 | 说明 | 建议 |
|---|---|---|---|
| `CONFIG_UBSAN` + `UBSAN_TRAP` + `UBSAN_SANITIZE_ALL` + `UBSAN_BOUNDS` | **y** | 对**全内核**做未定义行为/数组越界检查，每次访问都有额外判断；TRAP 还会直接崩 | **关**（P0，最大收益之一） |
| `CONFIG_DEBUG_LIST` | **y** | 每个链表操作都做完整性校验 | **关**（P0） |
| `CONFIG_SCHED_DEBUG` + `CONFIG_SCHEDSTATS` | **y** | 调度器统计/调试钩子 | **关**（P0，减轻调度路径开销） |
| `CONFIG_INIT_ON_ALLOC_DEFAULT_ON` | **y** | 每次分配内存都清零 | **关**（P0，内存+性能双赢） |
| `CONFIG_KASAN` + `KASAN_HW_TAGS` | **y** | 地址消毒器（MTE 版）；本机 MTE 开着，属调试特性 | **关**（P1；不打安全测试就关，省开销、缩镜像） |
| `CONFIG_KFENCE` | y（500ms 采样） | 采样内存错误检测 | 关（P2，收益小） |
| `CONFIG_SHADOW_CALL_STACK` | y | 影子调用栈，安全+少量开销 | 按需关（P2） |
| `CONFIG_BUG_ON_DATA_CORRUPTION` | y | 数据损坏即崩 | 可关（P2） |
| `CONFIG_DEBUG_INFO` / `DWARF4` | y | 只影响**构建时间/体积**，不影响运行 | 可留（想要符号就留） |
| `CONFIG_DETECT_HUNG_TASK` | y | 卡死检测线程，开销很小 | 可留 |

> 保留不动的：`CONFIG_LTO_CLANG_THIN=y`（好）、`CONFIG_CFI_CLANG=y`（**别关**，见下）、`ARM64_PAN/LSE/TLB_RANGE/PTR_AUTH`、`KALLSYMS`。

## 三、另一类：可以「加」的

| 方向 | 现状 | 建议 |
|---|---|---|
| zram / zswap / KSM | Image 里 `ZRAM/ZSMALLOC/ZSWAP/KSM` 都没有 | 但 Android 的 zram 通常在 **vendor 模块**里，先确认 `lsmod`/vendor_dlkm 有没有 zram；没有的话在 vendor 侧补 `ZRAM=m + lz4/zstd`，或内核侧开 `KSM` |
| 默认 IO 调度 | BFQ+KYBER 都在，但未定默认 | 用内核 cmdline `elevator=kyber`（或 bfq）固定，别用默认 mq-deadline |
| 默认队列 | fq_codel 可能为默认 | cmdline/util 设 `fq` 或 `cake` 更稳 |
| KPM | 镜像里有 `KernelSU: Start checking KernelPatch...`，但 BakaSU 是否真支持 KPM 要看 `CONFIG_KPM` | 想用 KPM 模块的话确认 `CONFIG_KPM=y` 且 KernelPatch 版本匹配；否则换 KernelSU-Next/ReSukiSU 那套 |
| BakaSU/SUSFS 版本 | 版本串带 `-PhantomBuilder` | 追最新 BakaSU + susfs4ksu，隐藏更干净、bug 更少 |
| cmdline | 现有 `cgroup.memory=nokmem stack_depot_disable=on kasan.stacktrace=off …` | 关掉 KASAN 后可去掉 `kasan.*`；`nokmem`、`stack_depot_disable` 是有利的，保留 |

## 四、**不要动**：clang 版本 / CFI

- 这版用 **clang r416183b (12.0.5)**，且 `CFI_CLANG=y`。GKI 的 CFI 类型哈希必须和你手机 vendor 分区里的预编译 `.ko` 一致，**换编译器会导致 vendor 模块 CFI 校验失败 → 起不来**。
- 所以：**想保留现有 vendor 模块，就保持同一套 clang r416183b + CFI 配置**，优化的收益来自「关调试项」，不是换编译器。
- 除非你打算连 vendor 模块一起重编（工作量和风险都大很多），才考虑升级 clang / 关 CFI。

## 五、预计收益（量级，非精确）

- 关 UBSAN + DEBUG_LIST + SCHEDSTATS/DEBUG + INIT_ON_ALLOC + KASAN：日常使用 **CPU 约省 10–25%（视负载，内存/系统调用密集场景更明显）**，镜像更小、开机更快、后台更省电。
- 具体数字必须实测（如 `perf`/`simpleperf`、安兔兔、`hackbench`、`fio`），我可以编出两版做 A/B。

## 六、怎么落地

1. 配置片段：同目录 `optimize-gki.fragment`（merge_config 格式，直接 `scripts/kconfig/merge_config.sh` 合并，或改 `build.config` 的 FRAGMENT）。
2. 或命令行等价：
   ```bash
   K=scripts/config
   $K -d UBSAN -d UBSAN_TRAP -d UBSAN_SANITIZE_ALL -d UBSAN_BOUNDS -d UBSAN_ARRAY_BOUNDS -d UBSAN_LOCAL_BOUNDS
   $K -d DEBUG_LIST -d SCHED_DEBUG -d SCHEDSTATS -d BUG_ON_DATA_CORRUPTION
   $K -d INIT_ON_ALLOC_DEFAULT_ON -d KASAN -d KFENCE
   $K -d SHADOW_CALL_STACK      # 可选
   make ARCH=arm64 olddefconfig
   ```
3. 用**同一套 clang r416183b + 同样 CFI** 重编 `Image.gz`，再用 AnyKernel3 打包（跟你现在的 zip 一样）。

---

_证据文件：`current/config.txt`（从你的 Image 提取的完整 .config）、`current/Image`（解压后内核）。_
