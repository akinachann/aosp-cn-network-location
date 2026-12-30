# 国内网络定位（NLP）模块

类原生系统（AOSP / LineageOS 等）在国内缺少可用的**网络定位提供者（NLP）**：官方 GMS 不可用，microG 自带 NLP 走国外服务器，纯 AOSP 干脆没有。无 GPS 时定位慢，天气、「按日出日落自动切换深色」等依赖定位的功能基本残废。

本模块把 `com.baidu.map.location`（百度网络定位 5.2.0）安装为系统预装应用，注册为系统**网络定位提供者**。在装有 microG 的设备上，会自动禁用 microG 自带的 fused / network 定位服务，让平台和 GMS 的定位都回落到百度。

## 效果

- 无 GPS 时秒级出结果（WiFi / 基站，精度约 40 m）。
- 系统 fused provider 走百度，天气 App、日出日落自动深色正常。

## 安装

1. 需要 root（Magisk / APatch / KernelSU Next；KernelSU 需先装 Magic Mount 之类的元模块）。
2. 安装模块 zip，重启。
3. 若天气 App 仍拿不到位置，再重启一次（首次安装需要两次开机才能完成权限修复）。
4. 首次定位时百度会弹一次隐私提示，手动点「同意」（无法自动化）。

## 验证

```bash
# network provider 应为 com.baidu.map.location、connected=true
adb shell dumpsys location | sed -n '/network provider:/,/fused provider:/p'

# 系统 fused provider 应为 com.android.location.fused（已回落到 AOSP）
adb shell dumpsys location | grep -A2 'fused provider'
```

若 `last location` 为空，下拉刷新一次天气 App，或：

```bash
adb shell cmd location set-location-enabled false
adb shell cmd location set-location-enabled true
```

## 说明

- 在 microG 设备上禁用其定位服务是必要的：否则 microG 会占住系统 fused 槽位，百度收不到请求。只禁用 fused / network 两个定位 Service，不影响 microG 其它功能。
- `com.baidu.map.location` 版权归百度所有，本仓库仅提供安装脚本与打包方式，供个人研究、自用。
- 网络定位需要 WiFi 或 SIM 卡。
- 极少数 ROM 用 `config_locationProviderPackageNames` 白名单限制 provider 包名，这种情况单靠模块无法解决。

## 卸载

在 root 管理器里删除模块并重启即可。
