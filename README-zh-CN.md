# Shizuku

[English](README.md)

## 背景

需要 root 的应用通常在 su shell 中运行命令，例如通过 `pm enable/disable` 启用或禁用组件。这种方式需要反复创建进程、解析文本输出，速度较慢且不够可靠；可实现的功能也受命令限制，即使 ADB 权限足够，应用仍需要 root。

Shizuku 使用不同的方式，详见下文。

## 使用指南与下载

<https://shizuku.rikka.app/>

## Shizuku 如何工作

应用使用系统 API（例如 `PackageManager#getInstalledPackages()`）时，Android 框架负责应用进程与 system server 之间的进程间通信。Android 使用 Binder 实现这种通信，服务端可以获取调用方的 UID 和 PID，并据此检查权限。

通常，一个 manager 对应 system server 中的一个 service。持有该 service 的 Binder 后，即可与它通信；应用启动时会收到系统服务的 Binder。

Shizuku 引导用户先通过 root 或 ADB 启动 Shizuku server。应用启动时，Shizuku server 的 Binder 也会发送给应用。Shizuku 在应用与系统服务之间转发请求，让应用以较高权限调用系统 API。实现可参见 `rikka.shizuku.server.ShizukuService` 的 `transactRemote` 方法及 `moe.shizuku.api.ShizukuBinderWrapper` 类。

## 开发者指南

### API 与示例

<https://github.com/RikkaApps/Shizuku-API>

### 从 v11 以前的版本迁移

现有应用仍可继续工作。迁移指南：

<https://github.com/RikkaApps/Shizuku-API#migration-guide-for-existing-applications-use-shizuku-pre-v11>

### 注意事项

1. **ADB 权限有限**：不同系统版本的 ADB 权限可能不同，参见 [Shell 权限](https://github.com/aosp-mirror/platform_frameworks_base/blob/master/packages/Shell/AndroidManifest.xml)。调用 API 前可通过 `ShizukuService#getUid` 判断服务是否运行于 ADB，或通过 `ShizukuService#checkPermission` 检查权限。
2. **Android 9 起限制隐藏 API**：普通应用需使用其他方式，例如 <https://github.com/LSPosed/AndroidHiddenApiBypass>。
3. **Android 8.0 与 ADB**：Shizuku 结合 `IActivityManager#registerProcessObserver` 和 API 26 起的 `registerUidObserver` 向应用发送 Binder。API 26 的 ADB 缺少调用后者的权限；对于可能不由 Activity 启动的进程，建议启动透明 Activity 来触发 Binder 发送。
4. **直接使用 `transactRemote`**：系统 API 在不同 Android 版本上可能不同。`android.app.IActivityManager` 在 API 26 及以上有 AIDL 形式，而 `android.app.IActivityManager$Stub` 仅存在于 API 26。`SystemServiceHelper.getTransactionCode` 也可能无法获取正确的事务码；例如 API 25 使用 `TRANSACTION_getInstalledPackages_47`。这种情况已处理，但仍可能有其他例外。`ShizukuBinderWrapper` 不会遇到该问题。

## 开发 Shizuku

### 构建

- 使用 `git clone --recurse-submodules` 克隆。
- 运行 Gradle 任务 `:manager:assembleDebug` 或 `:manager:assembleRelease`。

GitHub Actions 构建前会将 `api` 子模块更新到配置的 `v13.5.4` 分支最新提交。API 修复必须提交并推送到该分支，CI 无法使用本地未提交的修改。若仓库未跟踪 `api` 子模块引用，工作流会克隆 `.gitmodules` 中配置的地址和分支。

本地使用标准子模块方式时，先注册一次引用：

```bash
git submodule add -b v13.5.4 https://github.com/migrate-bricks/Shizuku-API.git api
git add .gitmodules api
```

提交并推送 `.gitmodules` 和 `api` 子模块引用。仅在 `.gitmodules` 中配置条目并不等于已注册子模块。可使用 `git ls-files --stage -- api` 验证，输出应以 `160000` 开头。

更新已注册的子模块到配置分支的最新提交：

```bash
git submodule sync -- api
git submodule update --init --remote --checkout -- api
git -C api log -1 --format='Shizuku-API commit: %H'
```

每次成功推送到 `v13.5.4` 或手动在分支上运行工作流后，CI 会创建独立的 GitHub 正式 Release，标题包含分支和构建号；其中包含 APK、manager ProGuard 映射、SHA-256 校验和与两个项目的提交 ID。标签包含运行 ID 和重试次数，以区分重新运行的构建。APK 和映射也会保存为工作流构建产物。如果发布被阻止，请在仓库设置中允许 Actions 写入仓库内容。

本地构建需要在仓库根目录提供包含 `KEYSTORE_FILE`、`KEYSTORE_PASSWORD`、`KEYSTORE_ALIAS` 和 `KEYSTORE_ALIAS_PASSWORD` 的 `signing.properties`；不会自动使用 Android 调试密钥。CI 推荐配置下文的四个 Secrets。如果四项都未设置，CI 会为每次运行生成临时密钥；只配置部分 Secrets 会导致构建失败。Release 的构建信息会标注签名方式。

### 生成签名密钥

在可信电脑上使用 JDK 自带的 `keytool`。如果已有当前安装 APK 的签名密钥，请使用已有密钥，而不是生成新的密钥。以下是 Windows Git Bash 示例：

```bash
keytool -genkeypair -v -keystore "$HOME/android-release.p12" -storetype PKCS12 -alias android-release -storepass 'password' -keypass 'password' -keyalg RSA -keysize 2048 -validity 10000
```

按提示填写证书信息。示例密码 `password` 很弱，正式使用时应将两处替换为相同的强密码。**命令行中的明文密码可能被 shell 历史记录或进程列表暴露**，请勿在共享电脑上使用这种方式。请在仓库外安全备份密钥库、别名和密码；丢失密钥后，无法继续更新用它签名的 APK。不要将密钥库、密码、Base64 内容或 `signing.properties` 提交到仓库。

同一密钥可以给多个应用签名，但更新已安装的应用时，必须使用与已安装版本相同的签名密钥。

配置 GitHub Actions：

1. 打开仓库 **Settings → Secrets and variables → Actions**，创建四个仓库 Secrets：
   - `KEYSTORE`：密钥库文件的 Base64 内容。
   - `KEYSTORE_PASSWORD`：密钥库密码；本示例为 `password`。
   - `KEYSTORE_ALIAS`：本示例为 `android-release`；若使用已有密钥，则填写其别名。
   - `KEYSTORE_ALIAS_PASSWORD`：密钥密码；本 PKCS12 示例与密钥库密码相同，为 `password`。
2. 在 Git Bash 中运行以下命令，将 Base64 内容直接复制到 Windows 剪贴板：

   ```bash
   set -o pipefail
   base64 -w 0 "$HOME/android-release.p12" | clip.exe
   ```

   将内容粘贴到 `KEYSTORE` Secret 后，清空剪贴板及剪贴板历史。Base64 内容包含密钥库，必须像原文件一样妥善保管。
3. 四项 Secrets 必须同时配置。四项都不配置时，每次 CI 运行会使用新的临时密钥；部分配置时构建失败。

本地构建时，在仓库根目录创建 `signing.properties` 并填入相同信息。`KEYSTORE_FILE` 可以是密钥库绝对路径，也可以是相对于 `manager` 模块的路径。该文件使用 Java properties 格式，特殊字符应按需转义；Windows 可使用带正斜杠的本机绝对路径：

```properties
KEYSTORE_FILE=C:/Users/your-name/android-release.p12
KEYSTORE_PASSWORD=<密钥库密码>
KEYSTORE_ALIAS=android-release
KEYSTORE_ALIAS_PASSWORD=<密钥密码>
```

同一个应用的更新必须使用相同签名密钥；不同临时密钥、固定密钥及官方密钥签名的 APK 不能互相覆盖升级。

`:manager:assembleDebug` 生成可调试的服务端，可附加调试器到 `shizuku_server`。在 Android Studio 的 Run/Debug 配置中应勾选 “Always install with package manager”，确保服务端使用最新代码。

## 许可证

项目代码采用 Apache-2.0 许可证，但有以下例外；具体条款以[英文原文](README.md#exceptions)为准：

- 除用于展示 Shizuku 本身外，禁止以任何方式使用原文中列出的启动图标文件。
- 项目整体并非自由软件。禁止将自行编译的 APK（包括修改后的版本）分发到任何应用商店，包括但不限于 Google Play、F-Droid 和 Amazon Appstore。
