# Multiple 4D Game — Build & Installation Guide (Phone-Only + PC)

## Option A: Build APK & AAB Using Only Your Android Phone (No PC Needed!)
Because compiling an Android `.apk` or `.aab` requires the Android SDK & Gradle, you can use **GitHub Actions** for free right from your Android phone's browser:
1. Create a free account on **github.com** and create a new repository (e.g. `Multiple4DGame`).
2. Extract `Multiple4DGame_PlayStore_Project.zip` on your phone (using **Files** or **ZArchiver**) and upload the contents of `Multiple4DGame_Android/` to your GitHub repository (make sure `.github/workflows/build_android.yml` is included).
3. Open the **Actions** tab on GitHub → click **Build Android APK & AAB** → tap **Run workflow**.
4. After ~3 minutes, tap the finished run and download:
   - **`Multiple4DGame-debug-apk`** → unzip and tap `app-debug.apk` to install and test directly on your Android phone!
   - **`Multiple4DGame-release-apk`** → release APK.
   - **`Multiple4DGame-release-aab`** → `.aab` bundle for Google Play Console.

## Option B: Build on a Computer (Android Studio)
1. Open `Multiple4DGame_Android/` in **Android Studio** (Ladybug or newer).
2. Let Gradle sync (targets `compileSdk 35`, `minSdk 29` / Android 10+).
3. **Debug APK:** `Build → Build Bundle(s) / APK(s) → Build APK(s)` (or `./gradlew assembleDebug`).
4. **Signed Play Store AAB:** `Build → Generate Signed Bundle / APK → Android App Bundle` (or configure `keystore.properties` and run `./gradlew bundleRelease`).
5. **Install via USB:** `adb install -r app/build/outputs/apk/debug/app-debug.apk`.
