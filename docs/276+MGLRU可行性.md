# 「升级到 5.10.276 + 同时有 MGLRU」可行性结论

## 直接结论
**严格意义上的「5.10.276 + MGLRU」不存在。**
- AOSP `android12-5.10`（含最新的 5.10.276）**没有 MGLRU 代码**：`mm/vmscan.c` 里 `lru_gen` 出现 **0 次**、`mm/Kconfig` 无 `CONFIG_LRU_GEN`。
- **Google 官方带 MGLRU 的 5.10 分支是 `android13-5.10`**（把 MGLRU 回移进了 5.10），我逐分支核对：`mm/vmscan.c` 里 `lru_gen` 出现 **161 次**，且版本一路到 **5.10.245**（`android13-5.10` / `android13-5.10-lts` 都是这个上限）。

## 所以「既能升级、又带 MGLRU」的上限 = 5.10.245
- 比你现在 v4b 的 **5.10.168 高 77 个 stable**（安全/bugfix 大幅补回）。
- 比 5.10.276 少 31 个 stable（276 是最后一版，仅 android12 分支走到）。
- 是**官方 android13-5.10 的 MGLRU**（非私改回移），比 simple_lmk 的 168 更可信、更新。

## 我尝试直接编 5.10.245 的情况（如实）
用现有流水线（按 android12-5.10 配置）直接拉 `android13-5.10-lts` 树来编，**源码能拉、MGLRU 在（gki_defconfig 有 CONFIG_LRU_GEN=y）**，但编译卡在**构建环境不匹配**：
- dtc 编译需要 `libyaml.h`（android13 的 dtc 带 yamltree，android12 的没有）——反复装 libyaml-dev 仍报找不到（疑似 AOSP 预置 clang 的 sysroot 不含 /usr/include）。
- 预置 clang 版本问题：android12 流水线用 r416183b，android13-5.10 期望更新的 clang（r487747 一类）。
- 结论：**这套 android12-5.10 流水线直接编 android13-5.10 不现实**，需要给 android13-5.10 单独配构建环境。

## 三条可行路线（你来定，我照做）
- **A（推荐，真能出 5.10.245+MGLRU）**：我搭一条 **android13-5.10 专属 CI**——`repo init -b android13-5.10-lts` 拉源码 + 它对应的 AOSP prebuilt clang（r487747）+ build/build.sh；再叠 BakaSU+SUSFS+BBRv3+HZ300+关调试插桩+MGLRU默认开。需要几轮调试，但方向正确、能成。
- **B**：用第三方现成的 android13-5.10 GKI（若有带 MGLRU 的现成 release）二次打包。省事但受限于别人的参数。
- **C**：二选一维持现状——要 MGLRU 用 **v4b(5.10.168+MGLRU)**；要新 base 用 **v3(5.10.276，无 MGLRU)**。

## 一句话
**276 和 MGLRU 二者不可兼得；能兼得的最好组合是 5.10.245（android13-5.10 官方 MGLRU）。** 要的话我走 A 路线把它编出来。
