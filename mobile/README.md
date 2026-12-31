# Foodie mobile app

The Android and iOS app for Foodie, built with Flutter.

**Status:** the default Flutter starter app. It doesn't connect to the API yet. The planned screens are in the [specification](../docs/specifications/product-specification.md#screens).

## Requirements

- Flutter 3.50.4 (stable channel), the version CI uses
- Android Studio, for the Android SDK and an emulator
- A Mac with Xcode, only for building the iOS app

Run `flutter doctor` to check your setup.

## Set up and run

Start an emulator, then run in PowerShell from this folder:

```powershell
flutter pub get
flutter run --dart-define=API_URL=http://10.0.2.2:8000/api
```

The app will read the API address from `API_URL`. The right value depends on where it runs:

| Running on | `API_URL` |
|---|---|
| Android emulator | `http://10.0.2.2:8000/api` |
| iOS simulator | `http://127.0.0.1:8000/api` |
| Physical phone on the same Wi-Fi | `http://<your-computer's-IP>:8000/api` |

To start the API, see the [backend README](../backend/README.md).

## Checks

```powershell
dart format .
flutter analyze
flutter test
```

CI runs these on every pull request.

## Where things go

Only `lib/main.dart` exists so far. New code goes here:

| Path | Contents |
|---|---|
| `lib/core/` | Shared code, such as the API client, navigation and theme |
| `lib/features/<feature>/` | One folder per feature, such as `auth` or `recipes` |
| `test/` | Tests |

See [AGENTS.md](../AGENTS.md#mobile-conventions) for the code conventions and [CONTRIBUTING.md](../CONTRIBUTING.md) for the workflow.
