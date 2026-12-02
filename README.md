# ToonStory AI Android — Online Free Starter v0.2

This project is a functional Android WebView prototype with:
- Script input and automatic sentence/newline scene splitting
- 2D cartoon scene preview with a moving character
- Hinglish/Hindi speech playback using voices available on the Android device
- 1080p canvas animation recording and saving to Movies/ToonStoryAI as WebM

## Important limitations (transparent)
- The export is **WebM, not MP4**. MP4 encoding requires a separate encoder/backend.
- Speech playback is not mixed into the exported video yet.
- This is template-based 2D animation, not AI-generated bespoke character animation.
- No cloud AI video provider is configured. Truly free, unlimited hosted AI generation is not generally available; free tiers have quotas and may require accounts/API keys.

## Build APK
1. Install Android Studio on a computer.
2. Open this project folder.
3. Allow Gradle sync.
4. Select Build > Build Bundle(s) / APK(s) > Build APK(s).
5. Install the generated APK on an Android phone.

A prebuilt APK is not included because this environment does not have Android SDK/Gradle installed.


## Build APK from a phone using GitHub Actions (cloud build)
1. Create a free GitHub account and a new repository.
2. Upload the contents of this project ZIP to the repository (not the ZIP file itself).
3. Open the repository's **Actions** tab and enable workflows if prompted.
4. Run **Build ToonStory AI APK** (or push to the `main` branch).
5. Open the completed workflow run, scroll to **Artifacts**, and download `ToonStoryAI-debug-apk`.
6. Extract the artifact ZIP and install `app-debug.apk` on Android. Allow installation from your browser/files app if Android asks.

The APK produced by this workflow is a debug APK for testing, not a Play Store release.
