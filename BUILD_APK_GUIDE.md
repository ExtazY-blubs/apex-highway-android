# APEX HIGHWAY 2.0 — Android Release APK & Web Package

## 3 Fast Ways to Install the APK on Your Android Phone

### 1. Automatic Cloud APK Build on Your GitHub (No Android Studio Needed)
1. Create a new repository on GitHub (`ExtazY-blubs`), e.g., `apex-highway-android`.
2. Upload all contents of this ZIP (`android-project/`, `www/`, `.github/`).
3. Go to the **Actions** tab -> click **Build Signed Android Release APK** -> **Run workflow**.
4. Download **`ApexHighway-v2.0-release-apk`** from the completed workflow run and install it on your phone.

### 2. Local Build in Android Studio
1. Open Android Studio -> **File > Open** -> choose the `android-project` folder.
2. Wait for Gradle sync, then select **Build > Generate Signed Bundle / APK** (or **Build > Build APK(s)**).
3. Your installable APK is generated at `android-project/app/build/outputs/apk/release/app-release.apk`.

### 3. Instant Offline Android App via Chrome (Zero Build)
1. Deploy the `www/` folder to GitHub Pages (`ExtazY-blubs.github.io/apex-highway`).
2. Open it in **Chrome on Android** -> tap **⋮** -> **Add to Home screen / Install app**.
