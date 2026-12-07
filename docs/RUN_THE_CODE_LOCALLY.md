# Run Monekin locally

## Set up Flutter

Install the Flutter version in `environment.flutter` in [pubspec.yaml](../pubspec.yaml), using the [Flutter SDK archive](https://docs.flutter.dev/install/archive). Use the Dart SDK bundled with that Flutter version.

| Target | Setup |
| --- | --- |
| Android | Install the Android toolchain, then start an emulator or connect a device with USB debugging enabled. [Android setup](https://docs.flutter.dev/platform-integration/android/setup) |
| Windows | On a Windows host, install Visual Studio with the **Desktop development with C++** workload. [Windows setup](https://docs.flutter.dev/platform-integration/windows/setup) |

Check that Flutter sees your toolchain and device.

```sh
flutter --version
flutter doctor -v
flutter devices
```

If the Android toolchain check reports a Java error, check the Java binary listed by `flutter doctor -v` and your `JAVA_HOME` setting.

## Prepare the project

Clone the repository, or open the root of your existing checkout.

```sh
git clone https://github.com/michael-bill/Monekin.git
cd Monekin
```

Install dependencies and generate the Drift, model, and translation files from the repository root.

```sh
flutter pub get
dart run build_runner build
```

Run code generation again after changing a Drift schema or a model that uses generated code. For translation-only edits, use `dart run slang`.

## Run the app

On Android, use the device ID from `flutter devices` in place of `DEVICE_ID`.

```sh
flutter run -d DEVICE_ID
```

If you already use Monekin on that phone, follow the [side-by-side installation guide](../android/README.md#run-alongside-an-existing-installation) first. An emulator also keeps test data separate from your phone.

On Windows, give the development build its own database file.

```powershell
flutter run -d windows --dart-define=MONEKIN_DB_NAME=monekin-dev.db
```

## Run the checks

From the repository root, after code generation, run the same analysis and unit/widget tests as [GitHub Actions](../.github/workflows/flutter-checks.yml).

```sh
dart pub get --directory app-marketplaces/play-store
flutter analyze --no-fatal-infos
flutter test
```

Smoke tests that launch the app are documented in the [integration test guide](../integration_test/README.md).

## Build an installer

- Android APK and app bundle builds are covered in the [Android build guide](../android/README.md#build-a-release).
- The [Windows installer guide](../windows/docs/make_installer.md) covers building and packaging the app as an `.exe`.
