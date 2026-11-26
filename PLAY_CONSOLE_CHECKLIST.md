# Google Play Console Publishing Checklist

1. **Create a Google Play Developer Account** at `play.google.com/console` ($25 one-time registration fee, works in your phone's browser).
2. **Host Privacy Policy:** Upload `PRIVACY_POLICY.md` (filled with your name & email) to GitHub Pages, Google Sites, or a public webpage and copy the URL.
3. **Build Signed Release AAB (`app-release.aab`):**
   - **Without a PC (using your Android phone):** Upload this project to a private GitHub repository, add your keystore secrets (`KEYSTORE_PATH`, `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD`), and run the included **GitHub Actions** workflow (`.github/workflows/build_android.yml`) to download `Multiple4DGame-release-aab`.
   - **On a PC (Android Studio):** Open project → **Build → Generate Signed Bundle / APK → Android App Bundle**, create a `.jks` keystore (save it safely!), and build `app-release.aab`.
4. **Create App in Play Console:**
   - App name: `Multiple 4D Game`
   - Default language: English
   - App or game: **Game** • Free
5. **Complete Store Listing:**
   - Paste Short & Full descriptions from `PLAY_STORE_LISTING.md`.
   - Upload `playstore_assets/icon_512x512.png` (App icon).
   - Upload `playstore_assets/feature_graphic_1024x500.png` (Feature graphic).
   - Upload the 4 `1080×1920` PNGs from `playstore_assets/` (Phone screenshots).
6. **Complete App Content Declarations:**
   - **Privacy Policy:** Paste your hosted URL.
   - **Ads:** Select "No, my app does not contain ads".
   - **Data Safety:** Select "No, my app does not collect or share user data".
   - **Content Rating:** Complete questionnaire (All No → Everyone / PEGI 3).
   - **Target Audience:** Ages 13+ (or All Ages).
7. **Upload & Roll Out:**
   - Go to **Production** (or **Closed Testing** if required for new personal Play Console accounts), upload `app-release.aab`, add release notes, and click **Submit for review**.
