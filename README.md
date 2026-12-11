# Xiaomi Mi 6 (`sagit`, Android 9.0 / Pie) — ReSukiSU (BakaSU) + SUSFS v2.4.0 内核构建仓库

面向 **小米 6 (`sagit`) MIUI 10 (`V10.4.3.0.PCACNXM`, Android 9.0 / Pie, API 28, Linux 4.4.153, msm8998)** 的 KernelSU (BakaSU) + SUSFS v2.4.0 内核构建仓库（支持 GitHub Actions 与本地 WSL2 / Ubuntu 22.04 编译，已真机实测稳定运行）。

> 若目标系统为 Android 8.0 (`V10.3.1.0.OCACNXM`, `sagit-o-oss`, Linux 4.4.78)，请使用独立仓库 `sagit-resukisu-susfs`。

---

## 特性与关键修复摘要

- **内核基线**：`MiCode/Xiaomi_Kernel_OpenSource` 分支 `sagit-p-oss`（锁定测试提交 `5853fcdb`，精确匹配 `4.4.153`、`sagit_user_defconfig`）
- **Root 方案**：[Baka-SU/BakaSU](https://github.com/Baka-SU/BakaSU)（原 ReSukiSU，实测 `v4.2.0-rc3` build `35307` / `dca70aef`，兼容 Android 9.0 与非 SAR `/init.rc`）
- **隐藏方案**：SUSFS **v2.4.0**（4.4 专用内核补丁 + BakaSU inline hooks + `CONFIG_KSU_SUSFS_PRIORITY_UID_FILTER`）
- **内置驱动**：
  - 音频：`CONFIG_SND_SOC_MSM8998=y` 已原生内置于 `sagit-p-oss`
  - Wi-Fi：默认内置同版本 4.4.153（LineageOS 16.0 `android_kernel_xiaomi_msm8998` 锁定提交 `34ea96391041c5fc04e39f6a49448daa634984a8`）的 `qcacld-3.0` + `qca-wifi-host-cmn` + `fw-api`，启用 WCN3990 / `CONFIG_HELIUMPLUS=y`，无需替换 `/vendor/lib/modules/qca_cld3_wlan.ko`
- **`sagit-p-oss` (4.4.153) 专项修复**（已全部集成在 `scripts/fixup_4.4_susfs.py`）：
  1. **修复开机 ~31 秒必现的 `sdcardfs` 内核崩溃**：`fs/sdcardfs/lookup.c` 中 `__sdcardfs_interpose()` 的 `struct dentry *ret_dentry;` 未初始化，导致 `MediaScannerService` 扫描 `Android/obb` 时在 `sdcardfs_lookup+0xe0` 触发 `NULL+0x59` Kernel Panic，已修复为 `struct dentry *ret_dentry = NULL;`。
  2. **移除 `/system` dm-verity 校验**：`arch/arm/boot/dts/qcom/msm8998.dtsi` 中 `fsmgr_flags = "wait,verify";` 改为 `"wait"`，避免自编译内核与已解锁 Bootloader 触发校验失败。
  3. **对齐 TWRP `ramoops` 内存布局**：`fs/pstore/ram.c` 调整为 `0x200000@0xB0000000`（`record=0x20000`, `console=0x100000`, `pmsg=0x80000`），遇到异常时可在 TWRP `/sys/fs/pstore` 读取崩溃日志。
  4. **Linux 4.4 SUSFS + BakaSU 移植适配**：移除 `<linux/bits.h>`、补全 `show_vma_header_prefix()` / `kmemdup_nul()` / `<linux/jump_label.h>` / `filename_lookup` 声明、移植 `show_smap()` 与 `newuname()`、移除 `KSU_SUSFS` 对 `THREAD_INFO_IN_TASK` 的依赖、修复 `fs/namespace.c` 重复 `kfree(mnt->mnt.data)`，并显式启用 `CONFIG_OVERLAY_FS=y`。

---

## 目录结构

```text
sagit-p-resukisu-susfs/
├── .github/workflows/build-sagit-p.yml  # GitHub Actions 自动构建（4.4.153 / sagit-p-oss）
├── patches/
│   ├── susfs_patch_to_4.4.patch         # SUSFS v2.4.0 Linux 4.4 专用内核补丁
│   └── susfs_inline_hook_bakasu.sh      # BakaSU inline hook 注入脚本
├── scripts/
│   ├── integrate_susfs.sh               # 一键集成 SUSFS + BakaSU + fixup（susfs 变体）
│   ├── integrate_ksu.py                 # 手动钩子集成脚本（nosusfs 变体）
│   ├── wire_kernelsu.sh                 # KernelSU 源码挂载脚本
│   ├── fixup_4.4_susfs.py               # 4.4.153 & sagit-p-oss 幂等适配修复脚本
│   └── integrate_builtin_wlan.py        # qcacld-3.0 内置 Wi-Fi 驱动集成脚本
└── tools/
    └── repack_boot.py                   # 将 Image.gz-dtb 替换进官版 boot.img 的重打包工具
```

---

## 构建方法

### 方式一：GitHub Actions 自动构建
推送本仓库到 GitHub 后，进入 **Actions** → **Build ReSukiSU + SUSFS kernel for Xiaomi Mi 6 (sagit, MIUI 10 / Android 9.0)** → **Run workflow**（默认 `variant=susfs`、`builtin_wlan=true`）。

构建完成后可在 **Releases (`latest-susfs`)** 或 **Artifacts** 下载：
- `Image.gz-dtb-susfs`：裸内核镜像（推荐用 `tools/repack_boot.py` 打包官版 `boot.img`）
- `sagit-p-resukisu-susfs.zip`：AnyKernel3 卡刷包
- `kernel-susfs.config` / `SHA256SUMS.txt`

### 方式二：本地 WSL2 (Ubuntu 22.04) 快速构建
在 WSL2 (`Ubuntu 22.04`) 中安装依赖后直接编译（约 3~5 分钟）：

```bash
sudo apt-get update && sudo apt-get install -y --no-install-recommends \
  git flex bison bc cpio zip unzip rsync libssl-dev libelf-dev \
  gcc-aarch64-linux-gnu gcc-arm-linux-gnueabi python3 make curl

mkdir -p ~/sagit-p-build && cd ~/sagit-p-build
REPO_DIR="/mnt/c/Users/cheng/Desktop/code/_temp/sagit-p-resukisu-susfs"

# 1. 拉取 sagit-p-oss (4.4.153) 内核与匹配版本的 qcacld-3.0 驱动、BakaSU
git clone --depth=1 --single-branch -b sagit-p-oss https://github.com/MiCode/Xiaomi_Kernel_OpenSource.git kernel
git init -q wlan-src && git -C wlan-src remote add origin https://github.com/LineageOS/android_kernel_xiaomi_msm8998.git
git -C wlan-src config core.sparseCheckout true
printf 'drivers/staging/qcacld-3.0/\ndrivers/staging/qca-wifi-host-cmn/\ndrivers/staging/fw-api/\n' > wlan-src/.git/info/sparse-checkout
git -C wlan-src fetch --depth=1 --filter=blob:none origin 34ea96391041c5fc04e39f6a49448daa634984a8
git -C wlan-src checkout -q --detach FETCH_HEAD
git clone https://github.com/Baka-SU/BakaSU kernel/KernelSU

# 2. 集成 SUSFS v2.4.0 + BakaSU + sagit-p-oss 修复 + 内置 Wi-Fi
bash "$REPO_DIR/scripts/integrate_susfs.sh" kernel
python3 "$REPO_DIR/scripts/integrate_builtin_wlan.py" kernel wlan-src

# 3. 生成配置并编译（与 workflow 配置完全一致）
cd kernel
make O=out sagit_user_defconfig
SC="scripts/config --file out/.config"
$SC --enable OVERLAY_FS --enable KSU --enable KALLSYMS --enable KALLSYMS_ALL \
    --disable KSU_TRACEPOINT_HOOK --disable COMPAT_VDSO --disable KSU_MANUAL_HOOK \
    --enable KSU_SUSFS --enable STAGING --enable ICNSS --enable WCNSS_MEM_PRE_ALLOC \
    --enable CNSS_GENL --enable QCA_CLD_WLAN
for w in HELIUMPLUS 64BIT_PADDR QCACLD_WLAN_LFR3 QCACLD_WLAN_LFR2 \
         WLAN_FEATURE_11W WLAN_FEATURE_LPSS QCOM_VOWIFI_11R \
         QCACLD_FEATURE_NAN WLAN_FEATURE_NAN_DATAPATH QCACLD_FEATURE_GREEN_AP \
         QCOM_TDLS QCOM_LTE_COEX MPC_UT_FRAMEWORK WLAN_OFFLOAD_PACKETS \
         FEATURE_TSO WLAN_FASTPATH WLAN_NAPI WLAN_TX_FLOW_CONTROL_V2 \
         WLAN_LRO WLAN_SYNC_TSF LFR_SUBNET_DETECTION MCC_TO_SCC_SWITCH \
         WLAN_FEATURE_DISA WLAN_SPECTRAL_SCAN; do $SC --enable "$w"; done
for o in SUS_PATH SUS_MOUNT SUS_KSTAT SPOOF_UNAME ENABLE_LOG \
         HIDE_KSU_SUSFS_SYMBOLS SPOOF_CMDLINE_OR_BOOTCONFIG OPEN_REDIRECT \
         SUS_MAP PRIORITY_UID_FILTER; do $SC --enable "KSU_SUSFS_$o"; done
make O=out olddefconfig
make O=out -j"$(nproc)" ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- \
     CROSS_COMPILE_ARM32=arm-linux-gnueabi- CC=aarch64-linux-gnu-gcc \
     KCFLAGS="-Wno-error -mstrict-align" HOSTCFLAGS="-fcommon"
```

产出位于 `~/sagit-p-build/kernel/out/arch/arm64/boot/Image.gz-dtb`。

---

## 刷入与重打包流程

1. **提取干净的 MIUI 10 `V10.4.3.0.PCACNXM` 官方 `boot.img`**（不含 Magisk ramdisk），留作救砖备份。
2. **从 Android 8.0 升级而来时，建议先在 TWRP 清理旧的 `/data/adb/*`**，避免旧版模块或 8.0 残留冲突。
3. **重打包 `boot.img`**：
   ```bash
   python tools/repack_boot.py stock_9.0_boot.img Image.gz-dtb-susfs sagit_p_boot_resukisu_susfs.img
   ```
4. **先 `fastboot boot` 临时测试，确认正常再正式刷入**：
   ```bash
   adb reboot bootloader
   fastboot boot sagit_p_boot_resukisu_susfs.img
   # 确认开机、Wi-Fi、声音、蓝牙、分身正常后：
   fastboot flash boot sagit_p_boot_resukisu_susfs.img
   ```
5. **安装与内核精确同版本的 BakaSU Manager APK**（例如对应提交 `dca70aef` 的 build `35307`，避免 Manager 与内核接口版本错配）。

---

## 实测推荐模块与 SUSFS 配置（含银行 App 过检 & 抓包）

### 1. 推荐稳定模块组合（已真机验证）
- **`magic_mount_rs`**（元模块，实测 `v4.0.2-747`）
- **`susfs4ksu`**（实测 `v2.4.0-R28`，状态 `✅ SuS ඞ`）
- **`MoveCertificate`**（实测 `v1.6.2`，支持 HttpCanary / Reqable 系统 CA 证书抓包）
- 保持 BakaSU 内核 **`kernel_umount = 1 (enabled)`**

实测效果：
- **中国农业银行 (`v11.3.1`)**、**中国工商银行** 均直接进入首页，无 Root 提示、无闪退（无需安装 HMA，无需关闭 USB 调试）。
- 系统级 CA 证书抓包（HttpCanary / Reqable）可用。

### 2. `/data/adb/susfs4ksu/config.sh` 推荐项
将内核版本精确伪装为小米 6 官版 MIUI 10 `V10.4.3.0.PCACNXM` 字符串：
```sh
spoof_cmdline=1
hide_loops=1
spoof_uname=1
hide_sus_mnts_for_all_or_non_su_procs=1
avc_log_spoofing=1
kernel_version='4.4.153-perf+'
kernel_build='#1 SMP PREEMPT Fri Aug 9 18:35:45 CST 2019'
```

---

## Android 9 (`sagit`) 实测避坑指南

### 1. Zygisk / LSPosed 兼容性实测结论（小米 6 Android 9 + BakaSU 35307）
| 模块 / 版本 | Android 9 实测结果 | 农行过检 |
|---|---|---|
| **KernelSU + SUSFS + `magic_mount_rs` + `MoveCertificate`** | ✅ 稳定运行，系统证书抓包可用 | ✅ **通过** |
| **`ReZygisk v1.0.0`** | ⚠️ Android 9 无 `system_lib_file` SELinux 标签，需手动 `chcon -R u:object_r:system_file:s0 /data/adb/modules/rezygisk/lib*` 才能激活；且 Android 9 老版 `linker64/libc.so` 卸载残留不如 Android 10+ 彻底 | ❌ 农行检出 Root |
| **`Zygisk Next v1.3.4` / `v1.5.3`** | ❌ 1.3+ 的 `zn-zygisk-loader64` 在 Android 9 卡死 `zygote64`（`read (4 != 0) failed with 5`） | 无法开机 |
| **`Zygisk Next v1.2.9.1`** | ❌ 限制 `MAX_KSU_VERSION=20000`，拒绝安装于 BakaSU `35307` | 无法安装 |
| **`NeoZygisk v2.4`** | ❌ Android 9 `libc.so` 缺少 `g_array` 符号，卸载失败 | 不适用 |

> **若临时需要 LSPosed**（例如偶发用 `TrustMeAlready` 抓强 SSL Pinning App）：
> - 推荐使用 **JingMatrix `LSPosed v1.10.2`**（实测 `Vector v2.2` 在 Android 9 上存在 `system_server` 加载竞态，导致 HMA 系统服务未运行）。
> - **务必删除或重命名 `/data/adb/modules/zygisk_lsposed/system.prop`**：其中的 `dalvik.vm.dex2oat-flags=--inline-max-code-units=0` 会直接导致农行、工行等加固 App 启动 `SIGKILL` 闪退。

### 2. Android 8.0 → 9.0 保留数据升级后的两个 MIUI 10 常见问题
1. **手机分身（`user 10`）App 无法打开 / 首次解锁触发 60s Watchdog 重启**：
   - 原因：8.0 → 9.0 首次解锁分身空间时，系统会在 `system_server` 里对分身海量应用数据做 CE SELinux MCS 标签迁移，耗时超过 60 秒触发 Watchdog。
   - 解决：用 root 预先按 Android 9 每应用 MCS 类别对 `/data/user/10/<pkg>` 执行 `chcon -R` 修复标签后，分身即可瞬间解锁并正常运行。
2. **切换手机分身时直接跳进后台管理（`RecentsActivity`），而不是进入桌面**：
   - 原因：系统内置的**内容中心 (`com.miui.newhome`)** 被更新到新版（如 `5.8.x`）后移除了 `NewHomeView.onDestory()`，与 MIUI 10 原厂桌面 `com.miui.home`（`4.10.0.920`）不兼容，切分身时双空间桌面抛出 `NoSuchMethodError` 崩溃。
   - 解决：执行 `pm uninstall-system-updates com.miui.newhome` 将内容中心卸载更新回退至原厂内置版 `1.0.4.2`，并在「系统应用更新」中关闭内容中心自动更新。
