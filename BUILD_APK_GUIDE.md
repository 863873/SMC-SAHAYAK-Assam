# Build an installable APK

## Option A — Android Studio (computer)
1. Extract this project ZIP.
2. Install Android Studio, Android SDK Platform 35 and JDK 17.
3. Open the extracted project folder in Android Studio and wait for Gradle sync.
4. Choose **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. When the build succeeds, Android Studio shows the APK location:
   `app/build/outputs/apk/debug/app-debug.apk`
6. Transfer that APK to your Android phone and install it. You may need to allow installation from the file manager you used.

## Option B — GitHub Actions (cloud build)
1. Create a GitHub repository and upload the contents of this project ZIP (the project folder contents, not the ZIP itself).
2. Ensure the default branch is named `main`.
3. Open the repository's **Actions** tab.
4. Select **Build SMC SAHAYAK Android APK** and choose **Run workflow**, or push a commit to `main`.
5. Open the completed workflow run.
6. Under **Artifacts**, download `smc-sahayak-assam-debug-apk`.
7. Extract the downloaded artifact; it contains `app-debug.apk`.

## Important
- The workflow creates a **debug APK** for pilot testing. It is not a production-signed release.
- A production release requires an organisation-controlled signing key, secure key storage, release build configuration, testing, privacy review and an authorised distribution process.
- Do not share signing passwords or private keystore files in chat or commit them to a public repository.
- This prototype has not yet been built or tested on a physical device. Test it before distributing it to SMC members.
- The app's Assamese/Bengali selector is currently a placeholder; the current resource content is English.
- Live administrator login, cloud publishing, district notices and synchronisation are not connected in this prototype.
