# Shizuku

[简体中文](README-zh-CN.md)

## Background

When developing apps that requires root, the most common method is to run some commands in the su shell. For example, there is an app that uses the `pm enable/disable` command to enable/disable components.

This method has very big disadvantages:

1. **Extremely slow** (Multiple process creation)
2. Needs to process texts (**Super unreliable**)
3. The possibility is limited to available commands
4. Even if ADB has sufficient permissions, the app requires root privileges to run

Shizuku uses a completely different way. See detailed description below.

## User guide & Download

<https://shizuku.rikka.app/>

## How does Shizuku work?

First, we need to talk about how app use system APIs. For example, if the app wants to get installed apps, we all know we should use `PackageManager#getInstalledPackages()`. This is actually an interprocess communication (IPC) process of the app process and system server process, just the Android framework did the inner works for us.

Android uses `binder` to do this type of IPC. `Binder` allows the server-side to learn the uid and pid of the client-side, so that the system server can check if the app has the permission to do the operation.

Usually, if there is a "manager" (e.g., `PackageManager`) for apps to use, there should be a "service" (e.g., `PackageManagerService`) in the system server process. We can simply think if the app holds the `binder` of the "service", it can communicate with the "service". The app process will receive binders of system services on start.

Shizuku guides users to run a process, Shizuku server, with root or ADB first. When the app starts, the `binder` to Shizuku server will also be sent to the app.

The most important feature Shizuku provides is something like be a middle man to receive requests from the app, sent them to the system server, and send back the results. You can see the `transactRemote` method in `rikka.shizuku.server.ShizukuService` class, and `moe.shizuku.api.ShizukuBinderWrapper` class for the detail.

So, we reached our goal, to use system APIs with higher permission. And to the app, it is almost identical to the use of system APIs directly.

## Developer guide

### API & sample

https://github.com/RikkaApps/Shizuku-API

### Migrating from pre-v11

> Existing applications still works, of course.

https://github.com/RikkaApps/Shizuku-API#migration-guide-for-existing-applications-use-shizuku-pre-v11

### Attention

1. ADB permissions are limited

   ADB has limited permissions and different on various system versions. You can see permissions granted to ADB [here](https://github.com/aosp-mirror/platform_frameworks_base/blob/master/packages/Shell/AndroidManifest.xml).

   Before calling the API, you can use `ShizukuService#getUid` to check if Shizuku is running user ADB, or use `ShizukuService#checkPermission` to check if the server has sufficient permissions.

2. Hidden API limitation from Android 9

   As of Android 9, the usage of the hidden APIs is limited for normal apps. Please use other methods (such as <https://github.com/LSPosed/AndroidHiddenApiBypass>).

3. Android 8.0 & ADB

   At present, the way Shizuku service gets the app process is to combine `IActivityManager#registerProcessObserver` and `IActivityManager#registerUidObserver` (26+) to ensure that the app process will be sent when the app starts. However, on API 26, ADB lacks permissions to use `registerUidObserver`, so if you need to use Shizuku in a process that might not be started by an Activity, it is recommended to trigger the send binder by starting a transparent activity.

4. Direct use of `transactRemote` requires attention

   * The API may be different under different Android versions, please be sure to check it carefully. Also, the `android.app.IActivityManager` has the aidl form in API 26 and later, and `android.app.IActivityManager$Stub` exists only on API 26.

   * `SystemServiceHelper.getTransactionCode` may not get the correct transaction code, such as `android.content.pm.IPackageManager$Stub.TRANSACTION_getInstalledPackages` does not exist on API 25 and there is `android.content.pm.IPackageManager$Stub.TRANSACTION_getInstalledPackages_47` (this situation has been dealt with, but it is not excluded that there may be other circumstances). This problem is not encountered with the `ShizukuBinderWrapper` method.

## Developing Shizuku itself

### Build

- Clone with `git clone --recurse-submodules`
- Run gradle task `:manager:assembleDebug` or `:manager:assembleRelease`

GitHub Actions updates the `api` submodule to the latest commit on the configured
`feature/v13.5.4` branch before building. API fixes must be committed and pushed to that
branch to be included; local uncommitted changes are not available to CI. If the
repository has no tracked `api` submodule reference, the workflow clones the
URL and branch configured in `.gitmodules` instead.

For the standard submodule setup locally, register the reference once:

```bash
git submodule add -b feature/v13.5.4 https://github.com/migrate-bricks/Shizuku-API.git api
git add .gitmodules api
```

Commit and push both `.gitmodules` and the `api` submodule reference. An entry in
`.gitmodules` alone does not register a submodule. Verify registration with
`git ls-files --stage -- api`; the output must contain an entry starting with
`160000`.

To update the registered submodule to the latest configured branch commit:

```bash
git submodule sync -- api
git submodule update --init --remote --checkout -- api
git -C api log -1 --format='Shizuku-API commit: %H'
```

Each successful push to `feature/v13.5.4` or manual run on a branch publishes a separate
GitHub release, titled with the branch and build number, containing the APK,
manager ProGuard mappings, SHA-256 checksums, and both source commit IDs. Tags
include a run ID and attempt number to keep reruns distinct. The APK and mappings
are also available as workflow artifacts. Enable Actions to write repository
contents in the repository settings if publishing is blocked.

Builds require `signing.properties` with `KEYSTORE_FILE`, `KEYSTORE_PASSWORD`,
`KEYSTORE_ALIAS`, and `KEYSTORE_ALIAS_PASSWORD`; there is no Android debug-key fallback.
For a stable signing key, configure all four corresponding GitHub Actions
secrets (`KEYSTORE` contains the base64-encoded keystore). If none are set, CI
generates a temporary key for that run; a partial configuration fails. Each
release identifies the signing method in its build information. Keep the same
keystore for future builds: an APK cannot update an installation signed with
another key, including a previous temporary key or the official signing key.

### Generate a signing key

Use the JDK's `keytool` on a trusted computer. If you already have the key used
to sign your installed APK, use that key instead of generating a new one.
For example, in Windows Git Bash:

```bash
keytool -genkeypair -v -keystore "$HOME/android-release.p12" -storetype PKCS12 -alias android-release -storepass 'password' -keypass 'password' -keyalg RSA -keysize 2048 -validity 10000
```

Follow the prompts for certificate details. This example uses the weak password
`password`; replace both occurrences with the same strong password for a real
signing key. **Passwords passed on the command
line may be visible in shell history and process listings**; avoid this method
on shared computers. Save the keystore, alias and password in a secure backup outside
the repository. Losing the key prevents updates to APKs signed with it. Never
commit the keystore, passwords, Base64 value, or `signing.properties`.
The same key can sign multiple apps, but updates to an installed app must use
the same signing key as the installed version.

To configure GitHub Actions:

1. In the repository, open **Settings → Secrets and variables → Actions** and
   create these four repository secrets:
   - `KEYSTORE`: the Base64-encoded keystore file.
   - `KEYSTORE_PASSWORD`: the keystore password (`password` in the example).
   - `KEYSTORE_ALIAS`: `android-release`, or your existing key's alias.
   - `KEYSTORE_ALIAS_PASSWORD`: the key password (the same as the keystore
     password for the PKCS12 example: `password`).
2. In Git Bash, copy the Base64 value directly to the Windows clipboard:

   ```bash
   set -o pipefail
   base64 -w 0 "$HOME/android-release.p12" | clip.exe
   ```

   Paste it into the `KEYSTORE` secret, then clear the clipboard and any
   clipboard history. The Base64 value contains the keystore and must be
   protected like the original file.
3. Configure all four secrets together. Without any of them, CI uses a new
   temporary key on every run; a partial configuration fails.

For local builds, create `signing.properties` at the repository root with the
same four values. `KEYSTORE_FILE` is an absolute keystore path, or a path
relative to the `manager` module. This is a Java properties file, so special
characters must be escaped as needed. For example, on Windows use a native
absolute path with forward slashes:

```properties
KEYSTORE_FILE=C:/Users/your-name/android-release.p12
KEYSTORE_PASSWORD=<keystore password>
KEYSTORE_ALIAS=android-release
KEYSTORE_ALIAS_PASSWORD=<key password>
```

The `:manager:assembleDebug` task generates a debuggable server. You can attach a debugger to `shizuku_server` to debug the server. Be aware that, in Android Studio, "Run/Debug configurations" - "Always install with package manager" should be checked, so that the server will use the latest code.

## License

The code for this project is available under the Apache-2.0 license.

### Exceptions

* You are **FORBIDDEN** to use image files listed below in any way (unless for displaying Shizuku itself).

  ```
  manager/src/main/res/mipmap-hdpi/ic_launcher.png
  manager/src/main/res/mipmap-hdpi/ic_launcher_background.png
  manager/src/main/res/mipmap-hdpi/ic_launcher_foreground.png
  manager/src/main/res/mipmap-xhdpi/ic_launcher.png
  manager/src/main/res/mipmap-xhdpi/ic_launcher_background.png
  manager/src/main/res/mipmap-xhdpi/ic_launcher_foreground.png
  manager/src/main/res/mipmap-xxhdpi/ic_launcher.png
  manager/src/main/res/mipmap-xxhdpi/ic_launcher_background.png
  manager/src/main/res/mipmap-xxhdpi/ic_launcher_foreground.png
  manager/src/main/res/mipmap-xxxhdpi/ic_launcher.png
  manager/src/main/res/mipmap-xxxhdpi/ic_launcher_background.png
  manager/src/main/res/mipmap-xxxhdpi/ic_launcher_foreground.png
  ```

* For the project as a whole, it is not free.
You are **FORBIDDEN** to distribute the apk compiled by **you**
(including modified, e.g., rename app name "Shizuku" to something else)
to any store (IBNLT Google Play Store, F-Droid, Amazon Appstore etc.).
