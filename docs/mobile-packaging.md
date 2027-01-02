# Mobile Packaging (Android / iOS)

English | [日本語](mobile-packaging_ja.md)

`eris build` can package a program for mobile platforms. These are packaging
targets, not plain target triples: each one cross-compiles the program, links
it with the ErisScript runtime, and drives the platform tooling that produces
an installable artifact.

| Target | Output | Verified |
| --- | --- | --- |
| `--target android-apk` | Signed `.apk` (arm64-v8a + x86_64) | Artifact build + signature verified |
| `--target ios-ipa` | Xcode project; unsigned `.ipa` on macOS | Project generation only (see below) |

## Android: `--target android-apk`

```sh
eris build app.ers --target android-apk --release -o app.apk
```

Pipeline:

1. Cross-compile the program to an object for `aarch64-linux-android24` and
   `x86_64-linux-android24`.
2. Build the runtime (`selfhost/runtime/*.c`) for each ABI with the NDK clang
   (the same source set as the Android release bundles). When the C sources
   are not at hand (binary-only install), a prebuilt archive is taken from
   `ERIS_ANDROID_RUNTIME` or `<install>/lib/android/<abi>/liberis_rt_self.a`.
3. Link `lib/<abi>/liberis_app.so` from the program object, the NDK's
   `android_native_app_glue.c`, and `selfhost/mobile/android/eris_android_bridge.c`.
   The generated manifest declares `android.app.NativeActivity` with
   `android.app.lib_name = "eris_app"`, so no Java/Kotlin code is involved.
4. Generate `AndroidManifest.xml` + `strings.xml`, run `aapt2 compile/link`,
   add the shared libraries, `zipalign`, and sign with `apksigner`.
   Signing uses the standard Android **debug key** (`~/.android/debug.keystore`,
   generated on first use). For release distribution, re-sign the aligned APK
   with your own keystore.

App metadata:

| Item | Source |
| --- | --- |
| App name | `--app-name`, else the `eris.toml` package name, else the file base name |
| Application ID | `--app-id`, else `app.eris.<sanitized name>` |
| versionName / versionCode | `eris.toml` version (default `1.0`); versionCode is derived as `major*10000 + minor*100 + patch` |

Requirements on the host:

- Android SDK with `build-tools` and a `platforms;android-*` package
  (`ANDROID_HOME` or `ANDROID_SDK_ROOT`).
- Android NDK r26+ (`ANDROID_NDK_HOME`, `ERIS_NDK`, or `<sdk>/ndk/<version>`).
- A JDK on `PATH` or `JAVA_HOME` (for `jar`, `keytool`, and `apksigner.jar`).

## iOS: `--target ios-ipa`

```sh
eris build app.ers --target ios-ipa -o hello-ios
```

This generates an Xcode project (`<name>.xcodeproj`, `Info.plist`,
`eris_ios_main.m`, `BUILDING.md`) on any host. The program entry symbol is
renamed to `eris_program_main` (an iOS executable's own `main` must call
`UIApplicationMain`; see `selfhost/mobile/ios/eris_ios_main.m`).

On macOS with Xcode installed, the same command additionally builds
`liberis_app.a` (runtime + renamed program object), runs `xcodebuild` with
signing disabled, and zips the result into `<name>-unsigned.ipa`.
Distribution signing always happens with the **owner's Apple Developer
account** in Xcode (Signing & Capabilities → Team); ErisScript never signs
with a team identity itself.

> Status: the iOS flow is provided as packaging scaffolding. It has not been
> verified on Apple hardware yet; the Android APK flow is the verified one.

## CI

`.github/workflows/mobile.yml` (manual `workflow_dispatch`, and pull requests
touching the mobile code) builds `examples/hello.ers` for both targets: the
Android job produces and signature-verifies an APK; the macOS job generates
the iOS project and builds the unsigned IPA.

## Performance Notes (Android / Mobile)

In long-running frame loops with cyclic heap allocations, the automatic cycle collector may occasionally produce a periodic frame-time spike when collecting accumulated garbage. Use `std:gc` (incremental pause budget / frame pacing) when consistent frame times are required.
