# Puzzle Master Android project — v1.1

Bilingual English/Hindi block puzzle packaged in an Android WebView app.

## Included in this build
- Responsive 8×8 block puzzle with score, best score and cleared-line counters.
- English/Hindi toggle and persistent language preference.
- Sound effects with an on/off control and saved preference.
- Visual placement/clear feedback and persistent best score.
- Google Mobile Ads SDK banner integration using Google's official TEST app/ad unit IDs.

## Build APK / AAB
1. Install Android Studio and Android SDK Platform 35.
2. Open this `PuzzleMasterAndroid` folder in Android Studio.
3. Let Gradle sync and install any requested SDK components.
4. For a test APK: **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
5. For Play Store: **Build → Generate Signed Bundle / APK → Android App Bundle**.

Package ID: `com.puzzlemaster.game`  
Version: `1.1` (versionCode 2)

## AdMob — IMPORTANT BEFORE PUBLIC RELEASE
The project currently uses Google's sample TEST App ID and TEST banner ad unit. These are safe for development only and do not generate revenue. Before release:
1. Create an AdMob app for Puzzle Master and create a banner ad unit.
2. Replace the sample App ID in `app/src/main/AndroidManifest.xml` with your own AdMob App ID.
3. Replace the sample banner unit ID in `MainActivity.java` with your own banner ad unit ID.
4. Check the current Google Mobile Ads / Play policies, add a privacy policy URL, complete the Play Console Data safety and ads declarations, and implement consent flows if required for the regions you serve.
5. Test with Google's test IDs. Never click your own live ads.

Do not publish with Google's sample test IDs. A live monetized release cannot be completed until the developer supplies their own AdMob IDs and privacy-policy details.

## Current build limitation
This source workspace does not have Android SDK/Gradle installed, so a compiled APK/AAB has not been produced or device-tested here. Open the project in Android Studio to sync and build it. Play Console registration, signing, closed testing, and review are separate steps.
