# Vast Offline Translater
**Creator: Prakash Vast**

An Android Studio starter project for an offline-first translator with:
- Text translation using Google ML Kit on-device translation.
- Animated live-audio waveform interface.
- Android speech-recognition input with offline preference requested.
- Android text-to-speech output.
- Ten starter language choices: English, Chinese (Mandarin), Spanish, French, Arabic, Hindi, Portuguese, Russian, German and Japanese.

## Important reality about offline support
This is a starter/MVP, not a finished production translator with every model bundled.
ML Kit translation models are downloaded on demand. The first download needs internet; after a model is downloaded, translation can run on-device. Model availability and language-pair support are determined by ML Kit.
Android speech recognition's `EXTRA_PREFER_OFFLINE` is only a request to the installed speech service. Some devices/services still require a network connection or a separately installed offline voice pack. Text-to-speech voice availability is also device-dependent.
The initial build does not bundle all ten translation models, camera OCR, live two-way turn detection, or hundreds of additional languages. These need separate model integration, storage/download management, testing and licensing review.

## Build
1. Install Android Studio (current stable) and Android SDK 35.
2. Open this folder as a project.
3. Allow Gradle to sync and download dependencies.
4. Connect an Android phone with USB debugging enabled, or use an emulator.
5. Press Run.

## App identity
- App name: Vast Offline Translater
- Creator: Prakash Vast
- Application ID: `com.prakashvast.vastofflinetranslater`

## Next engineering milestones
1. Add a real language-pack manager with model download status, size estimates and removal.
2. Add offline OCR/camera flow with script-specific OCR models.
3. Add robust speech-service capability checks and offline voice-pack guidance.
4. Add conversation mode with alternating speaker turns and playback.
5. Add more languages only after verifying on-device model coverage, quality, size and licensing.

## Build a free APK on GitHub (no builder watermark)
1. Create a new **public** repository on GitHub (public repositories get standard GitHub Actions minutes at no charge, subject to GitHub's current limits).
2. Upload the complete contents of this project folder to the repository. Make sure the `.github/workflows/build-apk.yml` file is included.
3. Open the repository's **Actions** tab and select **Build Android APK**.
4. Click **Run workflow**. Wait for the workflow to finish successfully.
5. Open the completed run and download the artifact named **Vast-Offline-Translater-debug-apk**. Extract the ZIP; inside is `app-debug.apk`.
6. Transfer `app-debug.apk` to your Android phone and install it. You may need to allow installation from that file app/browser.

This produces a debug APK for testing. It is not a Play Store release-signed APK. GitHub does not add a watermark to the APK. The workflow and build may still fail if source code or dependency issues need fixing; a successful green run is the confirmation that an APK was produced.
