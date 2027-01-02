# モバイルパッケージング（Android / iOS）

[English](mobile-packaging.md) | 日本語

`eris build` はプログラムをモバイルプラットフォーム向けにパッケージングできます。これらは通常のターゲット triple ではなく**パッケージングターゲット**で、プログラムのクロスコンパイル、ErisScript ランタイムとのリンク、各プラットフォームのツールによるインストール可能アーティファクトの生成までを行います。

| ターゲット | 出力 | 検証状態 |
| --- | --- | --- |
| `--target android-apk` | 署名済み `.apk`（arm64-v8a + x86_64） | アーティファクト生成と署名を検証済み |
| `--target ios-ipa` | Xcode プロジェクト。macOS では未署名 `.ipa` | プロジェクト生成のみ（下記参照） |

## Android: `--target android-apk`

```sh
eris build app.ers --target android-apk --release -o app.apk
```

パイプライン:

1. プログラムを `aarch64-linux-android24` と `x86_64-linux-android24` 向けにクロスコンパイルしてオブジェクト化。
2. ランタイム（`selfhost/runtime/*.c`）を NDK clang で各 ABI 向けにビルド（Android リリースバンドルと同じソースセット）。C ソースが手元にない場合（バイナリのみのインストール時）は、`ERIS_ANDROID_RUNTIME` または `<install>/lib/android/<abi>/liberis_rt_self.a` のビルド済みアーカイブを使用。
3. プログラムのオブジェクト、NDK の `android_native_app_glue.c`、`selfhost/mobile/android/eris_android_bridge.c` をリンクして `lib/<abi>/liberis_app.so` を生成。生成されるマニフェストは `android.app.lib_name = "eris_app"` の `android.app.NativeActivity` を宣言するため、Java/Kotlin コードは不要。
4. `AndroidManifest.xml` と `strings.xml` を生成し、`aapt2 compile/link`、共有ライブラリの追加、`zipalign`、`apksigner` による署名を実行。署名には標準の Android **デバッグキー**（`~/.android/debug.keystore`、初回時に自動生成）を使用。リリース配布時は、整列済み APK を自分のキーストアで再署名すること。

アプリのメタデータ:

| 項目 | 決定方法 |
| --- | --- |
| アプリ名 | `--app-name`、なければ `eris.toml` のパッケージ名、なければファイルのベース名 |
| アプリケーション ID | `--app-id`、なければ `app.eris.<サニタイズ済み名前>` |
| versionName / versionCode | `eris.toml` のバージョン（既定 `1.0`）。versionCode は `major*10000 + minor*100 + patch` で導出 |

ホスト側の要件:

- `build-tools` と `platforms;android-*` を含む Android SDK（`ANDROID_HOME` または `ANDROID_SDK_ROOT`）
- Android NDK r26 以降（`ANDROID_NDK_HOME`、`ERIS_NDK`、または `<sdk>/ndk/<version>`）
- `PATH` 上または `JAVA_HOME` の JDK（`jar`、`keytool`、`apksigner.jar` 用）

## iOS: `--target ios-ipa`

```sh
eris build app.ers --target ios-ipa -o hello-ios
```

任意のホストで Xcode プロジェクト（`<name>.xcodeproj`、`Info.plist`、`eris_ios_main.m`、`BUILDING.md`）を生成します。プログラムのエントリシンボルは `eris_program_main` にリネームされます（iOS 実行ファイル自身の `main` は `UIApplicationMain` を呼ぶ必要があるため。`selfhost/mobile/ios/eris_ios_main.m` 参照）。

macOS + Xcode 環境では、同じコマンドでさらに `liberis_app.a`（ランタイム + リネーム済みプログラムオブジェクト）のビルド、署名無効での `xcodebuild`、`<name>-unsigned.ipa` への zip 化までを行います。配布用の署名は常に**オーナー自身の Apple Developer アカウント**で Xcode から行います（Signing & Capabilities → Team）。ErisScript 側がチーム ID で署名することはありません。

> 状態: iOS フローはパッケージングの足場として提供します。Apple 実機での検証はまだ行っていません。検証済みなのは Android APK フローです。

## CI

`.github/workflows/mobile.yml`（手動 `workflow_dispatch` と、モバイル関連コードに触れる pull request）で `examples/hello.ers` を両ターゲット向けにビルドします。Android ジョブは APK を生成して署名を検証し、macOS ジョブは iOS プロジェクトの生成と未署名 IPA のビルドを行います。

## パフォーマンス注記（Android / モバイル）

循環参照を含むヒープ確保を続ける長時間フレームループでは、蓄積した循環オブジェクトの自動回収タイミングで周期的なフレーム時間のスパイクが生じる場合があります。フレーム時間を一定に保ちたい場合は、`std:gc`（インクリメンタル停止上限・フレームペーシング）の利用を推奨します。
