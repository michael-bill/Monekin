# Build Monekin for Android

Follow the [local setup guide](../docs/RUN_THE_CODE_LOCALLY.md) to install the toolchain and generate the code. The first build may download Android toolchain components such as the NDK. A debug build uses Android's debug signing key.

## Run alongside an existing installation

The default Android application ID is `com.monekin.app`. To give your test build its own app entry and database on the same phone, add a `debug` block inside `buildTypes` in [app/build.gradle](app/build.gradle), next to the existing `release` block.

```groovy
debug {
    applicationIdSuffix = '.dev'
}
```

Run `flutter devices` from the repository root, then use the Android device ID in `flutter run -d DEVICE_ID`. Android installs the debug build as `com.monekin.app.dev`, with its own app data. Both copies use the Monekin label.

To copy your data across, export a **Full backup** from **Settings → Data → Export** in the existing app. Restore it in the test copy through **Settings → Data → Restore Backup**. Restoring replaces the data in the copy where you open the backup. A backup from a newer database schema may require a newer checkout.

## Build a release

Place your release keystore at `android/keys/key.jks`. Create `android/keys/key.properties` with the corresponding values.

```properties
storePassword=<your-store-password>
keyPassword=<your-key-password>
keyAlias=<your-key-alias>
storeFile=../keys/key.jks
```

Keep the keystore and properties file out of Git. The `storeFile` path is relative to `android/app`.

From the repository root, build a release APK for direct installation or an Android App Bundle for distribution.

```sh
flutter build apk --release
flutter build appbundle --release
```

| Build | File |
| --- | --- |
| APK | `build/app/outputs/flutter-apk/app-release.apk` |
| App Bundle | `build/app/outputs/bundle/release/app-release.aab` |
