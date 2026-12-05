# 工作流参考（可复现）

本目录的 `build.yml` / `kernel-custom.yml` 是实际跑通的 GitHub Actions 工作流（基于 zzh20188/GKI_KernelSU_SUSFS 流水线），针对本项目做了以下改动：

1. **性能优化步骤**：`应用性能优化（关闭调试插桩）` —— 关 UBSAN/KASAN/KFENCE/DEBUG_LIST/SCHED_DEBUG/SCHEDSTATS/INIT_ON_ALLOC，设 HZ=300，开 KSM。
2. **SUSFS 修复**：`修复 SUSFS fs/stat.c（5.10.276 上下文漂移）` —— 调用 `fix_stat.py` 重建 `vfs_statx` 的 SUSFS 钩子（否则 hunk 冲突 + unused variable 编译失败）。
3. **补齐 build-tools 的 ld**：`补齐 build-tools 的 ld` —— 把 binutils 软链进 build-tools 目录，消除 BBG 在 clean 阶段 `ld 不存在` 的噪声。
4. **GKID 通用性能补丁集**：逐条 dry-run 后应用（9 项，2 项版本漂移自动跳过）。
5. **BBG 基带守卫**、**BBRv3 网络增强**：流水线自带开关，`use_bbg=true` / `use_networking=true`。

## 使用方法
1. fork 上游流水线仓库（zzh20188/GKI_KernelSU_SUSFS）到你账号；
2. 用本目录的 `build.yml` / `kernel-custom.yml` 覆盖对应文件，`fix_stat.py` 放仓库根目录；
3. Actions → 「Android 内核构建-自定义」→ 参数：
   - `kernel_version=5.10`
   - `kernelsu_variant=BakaSU`
   - `os_patch_level=lts`（= 5.10.276）
   - `use_bbg=true`、`use_networking=true`（开 BBRv3/IPSet）
   - `artifact_upload_mode=仅上传 AnyKernel3.zip`
4. 下载产物 `BakaSU_kernel-android12-5.10-X-AnyKernel3.zip`（内含 AnyKernel3 刷机包）。

> 注意：本目录文件仅为「参考/复现」，直接放到其他仓库需按各自流水线结构适配。
