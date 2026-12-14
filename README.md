# weather_app

A small Flutter weather UI: a greeting, a city search field, and a horizontal row of city cards with the
temperature and a one-word condition.

![The home screen](docs/screenshots/home.png)

The data is static in `lib/main.dart`; the app makes no weather API call, so it runs with no key and no
network account. The photos are loaded from remote URLs.

## Run it

```bash
flutter pub get
flutter run           # or: flutter run -d chrome
```

## Project layout

```
lib/main.dart    the whole app: theme, home screen, city cards
test/            widget test for the home screen
web/             web target, used for the screenshot above
android/ ios/    platform projects
```

## Verification

Checked on this branch, Flutter 3.50.3 / Dart on Linux:

| Check | Command | Result |
| --- | --- | --- |
| Static analysis | `flutter analyze` | No issues found |
| Widget test | `flutter test` | 1 test passed |
| Web build | `flutter build web --release` | Built `build/web` |
| Screenshot | headless Chrome at 390x844 against that build | `docs/screenshots/home.png` |
| Android APK | `flutter build apk --debug` | Run by GitHub Actions on every push and pull request |

What the branch changed to get there:

- The Material import moved to `material_ui` (the old `package:flutter/material.dart` is deprecated), with
  `const` constructors and named `key` parameters on both widgets, so the analyzer is clean.
- The default counter test tapped a counter this app does not have, so it could never pass. It is replaced
  by a widget test that opens the app on a phone-sized surface and checks the home screen renders. The test
  answers the remote image requests with a 1x1 PNG, because a widget test has no network.
- The "My locations" row overflowed by 10 pixels at 390dp wide. The title is now in an `Expanded`, so it
  shrinks instead of overflowing.
- `google_fonts` 4.0.4 does not compile on this Dart SDK (constant evaluation error in
  `google_fonts_variant.dart`), so it moved to 6.2.1. The minimum SDK constraint went from 2.12 to 3.0 for
  the same reason: `super.key` needs 2.17 or newer.
- Android was on the 2022 Gradle setup, which current Flutter refuses to build, so the APK step would have
  failed. Moved to Gradle 9.5.0 / AGP 9.3.1 / Kotlin 2.4.20 with the same applicationId and namespace.
- MIT LICENSE, the CI workflow, and a `.gitignore` (the repo had none, so `build/` and `.dart_tool/` were one
  `git add` away from being committed).

Known issues, visible in the screenshot above: the background photo does not load, because the URL the app
uses (`https://i.ibb.co/Y2CNM8V/new-york.jpg`) answers HTTP 400; the city cards and their own photos do
render. The third card is clipped at the right edge because the row scrolls horizontally.

Not verified: the Android APK beyond what CI runs, and nothing was tested on a physical device.
