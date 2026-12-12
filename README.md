# InstallerX Revived — MIUI 系统安装器定制版

> 本仓库是 [wxxsfxyzm/InstallerX-Revived](https://github.com/wxxsfxyzm/InstallerX-Revived) 的定制 fork，
> 经 [chenran0408/InstallerX-Revived](https://github.com/chenran0408/InstallerX-Revived) 改造而来，
> 面向将 InstallerX 内置到 MIUI / HyperOS ROM、替换系统包安装器的场景。

## 与原版的区别

本 fork 相对上游做了以下修改：

| 项目 | 上游默认 | 本 fork |
| --- | --- | --- |
| 包名（applicationId） | `com.rosan.installer.x.revived` | `com.miui.packageinstaller` |
| 版本号 | 由 git 提交动态生成 | `6.5.7.0`（versionCode `999999`） |
| 桌面图标 | 默认显示 | **默认隐藏**（设置内可重新开启） |
| 应用图标资源 | 上游原版自适应图标 | **保持上游原版图标** |
| 签名 | 发布密钥 | **AOSP platform 测试密钥**（`platform.pk8` / `platform.x509.pem`） |

### 说明

- **包名**：沿用父 fork 的 `com.miui.packageinstaller`，用于以「应用包管理组件」身份 drop-in 替换 MIUI / HyperOS 系统安装器。
- **默认隐藏图标**：`AndroidManifest.xml` 中 launcher `activity-alias` 设为 `android:enabled="false"`，并将 `showLauncherIcon` 默认值改为 `false`。桌面不显示图标，但仍可通过「系统设置 → 应用 → InstallerX → 打开设置」或安装 APK 时选择进入设置页。
- **原版图标**：移除了父 fork 替换为 MIUI 原生安装器的 PNG 图标，恢复上游 `mipmap-anydpi` 自适应图标（前景/背景/单色 drawable 与上游完全一致）。
- **签名**：使用 AOSP 公开的 platform 测试密钥签名，便于在同样使用该密钥签名的自定义 ROM 上获得平台权限。

> ⚠️ **注意**：AOSP 公开 platform 测试密钥只在同样用该密钥签名的系统（自建 / AOSP 类 ROM）上才有平台签名权限；真机 MIUI / HyperOS 使用小米自己的私钥，公开测试密钥在真机上无法获得系统签名权限。以系统包管理器包名替换安装器属于高风险操作，可能导致卡第二屏或无法开机，刷入前务必核对目标机型的真实包名、挂载路径与权限文件。

## 构建

使用 GitHub Actions 免费构建（无需本地环境）：

1. Fork 本仓库；
2. 在仓库 `Settings → Secrets and variables → Actions` 中配置签名密钥（见 `.github/workflows/build-miui-platform.yml`）：
   - `SIGNING_KEY_STORE_BASE64`：platform keystore 的 base64
   - `SIGNING_STORE_PASSWORD` / `SIGNING_KEY_ALIAS` / `SIGNING_KEY_PASSWORD`
3. 在 `Actions` 页手动触发 **Build MIUI Platform-Signed APK**；
4. 构建完成后从该次运行的 Artifacts 下载 `InstallerX-MIUI-platform-signed.apk`。

本地构建同样支持：在项目根目录放置 `keystore.properties`（格式见 workflow），然后执行：

```bash
./gradlew assembleStableRelease
```

产物位于 `app/build/outputs/apk/stable/release/`。

## 上游文档

完整使用说明见 [docs/README_CN.md](docs/README_CN.md)（含英文等多语言版本）。
