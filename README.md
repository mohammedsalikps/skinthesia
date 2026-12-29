# Skinthesia — first Android prototype (v0.1.0)

The first prototype of the Skinthesia skin-health Android app, written in Kotlin with Jetpack Compose.

> **Superseded.** Development continued in [skinthesia_final_mvp](https://github.com/mohammedsalikps/skinthesia_final_mvp), which adds the ESP32 probe firmware, a Python probe diagnostics tool, unit tests, CI, screenshots and full documentation. Start there; this repository is kept as a record of the first iteration.

## What is in this prototype

- A single-module Android app (`app/`), version `0.1.0`, minimum SDK 26.
- Compose screens for onboarding, questionnaire, selfie capture, probe and sensor measurement, combined analysis, report, plan, progress, learning articles, consultation, community and marketplace.
- **Simulated analysis and hardware.** Skin analysis comes from `FakeCameraSkinAnalysisProvider` and `FakeCombinedSkinAnalysisProvider`, and consultation experts are simulated. No machine-learning model and no physical probe is connected in this version.
- No automated tests and no firmware.

Nothing in this app is a medical device or gives medical advice.

## Build

Open the project in a current Android Studio, or run:

```bash
./gradlew :app:assembleDebug
```

The build uses the Gradle wrapper in this repository and needs the Android SDK installed.

## Fonts

The app bundles Inter and Playfair Display under the SIL Open Font License; the license texts are in [`licenses/`](licenses).

## License

No license has been chosen for the application code yet; all rights reserved by the author until one is added.
