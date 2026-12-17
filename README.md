# Fuxi Settings UI v0.1 — Hook diagnostic source

Target:
- Xiaomi 13 (`fuxi`, model `2211133C`)
- HyperOS `OS4.0.36.0.XEOCNXM`
- Android API 37
- LSPosed v2.2.2 (7975), Modern libxposed API 102

## What this version does

This is a **diagnostic-only LSPosed module source project**. It logs:
1. that the module was loaded into a process;
2. that `com.android.settings` was loaded and its default class loader is available.

It deliberately does not hook any Settings method, change UI, modify APKs, or touch system partitions. This is the safe first stage before adding UI hooks.

## Build requirements

- Android Studio / Android Gradle Plugin 8.10.1
- JDK 17+
- Android SDK Platform 37
- Internet access on the build computer for Gradle/Maven dependencies

Open this folder in Android Studio and build `app` > `assembleDebug`.
Expected APK:
`app/build/outputs/apk/debug/app-debug.apk`

Dependency:
`io.github.libxposed:api:102.0.0` is `compileOnly`; the framework supplies the API at runtime.

## Install and test

1. Build and install the APK as a normal app.
2. In LSPosed, enable `Fuxi Settings UI`.
3. Keep the scope limited to `com.android.settings` only.
4. Force-stop Settings or reboot.
5. Open Settings.
6. Check LSPosed logs for:
   - `Module loaded`
   - `TARGET_PACKAGE_LOADED`

Do not enable `system`, `android`, System UI, or any other scope for this diagnostic build.

## Safety / rollback

- Disable the module in LSPosed and force-stop Settings to roll back.
- No KernelSU system module is needed for this diagnostic stage.
- No platform signing key is needed.
- The original Settings APK and both resource overlays remain untouched.

## Important compatibility note

This project targets modern libxposed API 102. The installed LSPosed build reports v2.2.2 (7975), but a successful build/install does not prove runtime compatibility. The log test on the actual device is the acceptance test. If the module is rejected for API version or fails to load, do not widen scope; capture the LSPosed log and revise the API target.
