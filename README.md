# xaga TWRP builder

基于 [wjy1065676928/myron-twrp-builder](https://github.com/wjy1065676928/myron-twrp-builder) 的 TWRP 构建流程，
为 Redmi Note 11T Pro / 11T Pro+ (**xaga**) 编译 [TWRP-Test](https://github.com/TWRP-Test) 的
`twrp-16.0`（LVGL 新 UI）recovery。本仓库由 myron（SM8850）版本移植而来。

设备树：[hty0712/xaga_twrp16](https://github.com/hty0712/xaga_twrp16)（分支 `16`）

在 Actions 里手动运行 `Build TWRPs` 即可，产物为该 run 的 artifact
`twrp-xaga-<date>`，其中包含 **`vendor_boot.img`**。

## 与 myron 版本的差异

| 项目 | myron | xaga |
| --- | --- | --- |
| 平台 | SM8850（QTI） | MT6895（MTK） |
| 设备树 | `MissMyTime/twrp_device_sm8850` | `hty0712/xaga_twrp16` |
| 设备路径 | `device/xiaomi/myron` | `device/xiaomi/xaga` |
| lunch | `twrp_myron-ap2a-eng` | `twrp_xaga-bp2a-eng` |
| 构建目标 | `recoveryimage` | `vendorbootimage`（recovery 打进 vendor_boot，`TARGET_NO_KERNEL := true`） |
| 产物 | `recovery.img` | `vendor_boot.img` |

## 配置文件字段（`TWRP/configs/*.config.json`）

```json
"Device": {
  "Repo": "https://github.com/hty0712/xaga_twrp16",
  "Branch": "16",
  "Location": "device/xiaomi/xaga",
  "SourceLocation": ".",
  "DeviceName": "xaga",
  "Makefile": "twrp_xaga",
  "LunchTarget": "twrp_xaga-bp2a-eng",
  "BootPartition": "vendorboot",
  "PatchScript": "",
  "BoardShippingApiLevel": "",
  "ExtraFixes": ""
}
```

| 字段 | 说明 |
| --- | --- |
| `Location` | 设备树在源码树中的放置路径 |
| `SourceLocation` | 设备树在仓库内的子目录；仓库根目录即设备树时写 `"."`（xaga_twrp16 属于这类） |
| `LunchTarget` | 显式 lunch 目标；留空则按内置列表依次尝试 |
| `BootPartition` | 生成 `<partition>image`，如 `recovery` / `vendorboot` |
| `PatchScript` | 设备树自带的额外补丁脚本（相对设备树根） |
| `BoardShippingApiLevel` | 非空时强制改写 `BOARD_SHIPPING_API_LEVEL`（xaga 保持 31，留空） |
| `ExtraFixes` | 逗号分隔的设备相关修复，见下 |

### ExtraFixes（默认全部关闭）

移植过来的三处修复都是 **myron（QTI/SM8850）专属**，xaga 不需要，因此默认关闭：

| 名称 | 作用 | 适用条件 |
| --- | --- | --- |
| `prop_versions` | 改写 `build/make/core/Makefile` 里 prop.default 的 release/sdk/security_patch | 设备树使用 `BOARD_RECOVERY_BUILD_PROP_VERSION_*`（TWRP-Test 的 build 未实现） |
| `qti_vintf_keymint` | 补 `android.hardware.security.keymint-qti.xml` fragment 并加 copy 规则 | manifest 缺 KeyMint/Weaver 声明且使用 QTI keymint |
| `mtp_adb_guard` | 修 `init.recovery.usb.rc` 的 `mtp,adb` 分支并加 8 秒兜底 service | 切换 MTP 后 ADB 断开且不自愈时 |

需要时改成例如 `"ExtraFixes": "mtp_adb_guard"` 即可；脚本内部也会先校验模式，
设备树不匹配时打印 `[skip]` 后正常退出，不会中断构建。

## 仍然保留的设备无关修复

这些是 TWRP-Test（twrp-16.0）+ AOSP16 的通用问题，xaga 同样适用：

- 删除 `system/sepolicy/vendor/hal_hwcrypto_default.te`（board API 分支未展开导致 checkpolicy 失败）
- `system/vold/Weaver1.cpp` 的 getConfig 重试（模式不匹配时仅告警）
- `system/extras/partition_tools/Android.bp` 的 `lp*` 模块改为 `host_supported`
- `device.mk` 追加 `PRODUCT_APEX_SYSTEM_SERVER_JARS += com.android.crashrecovery:service-crashrecovery`
- 仅当设备树自带 `prebuilt/odm` 时，才给 recovery ramdisk 的 rsync 加 `--exclude=/root/odm`

## CI 内存约束

GitHub 托管 runner 只有约 15.6G RAM / 4 核，而 AOSP16 的 `soong_build` 分析
Android.bp 阶段实测需要 28G 以上。内存打满后平台会直接回收整台 runner，日志表现为：

```
Got signal: terminated
##[error]The runner has received a shutdown signal...
```

所以 `♈ Free disk space and add swap` 步骤会建立两级 swap：

| 类型 | 大小 | 说明 |
| --- | --- | --- |
| zram（zstd，优先级 100） | 24G | 压缩页放内存，冷页压缩比 2-4x，不占磁盘；模块不可用时自动跳过 |
| `/swapfile`（优先级默认） | 12G | 兜底；比原来 16G 小，给 `out/` 留出磁盘余量 |

`♎ Build it` 每 2 分钟打印 `free -h` + 内存占用前 5 的进程，失败时额外打印
`swapon --show` / `zramctl` / `dmesg`，便于确认是 soong 分析还是 ninja 编译阶段顶不住。

## 刷入

`vendor_boot.img` 只含 recovery ramdisk，内核仍由 ROM 的 `boot.img` 提供，
因此 **TWRP 与 ROM 的内核版本必须匹配**（当前 xaga 树对应 5.10.269 内核的 Android 16 ROM）。

```bash
fastboot flash vendor_boot vendor_boot-xaga-<date>.img
```

