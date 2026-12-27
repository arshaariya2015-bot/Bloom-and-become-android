# Build the Bloom & Become APK for free with GitHub Actions

1. Create a **new public GitHub repository** for the Android project (or use a private repo if your GitHub Actions allowance supports it).
2. Extract this ZIP and upload the **contents of the `BloomAndBecomeAndroid` folder** to the repository root. Make sure `app/`, `build.gradle`, `settings.gradle`, and `.github/` are at the repository root.
3. Commit the files to the `main` branch.
4. Open the repository's **Actions** tab. Select **Build Bloom & Become APK** and tap **Run workflow** if it has not started automatically.
5. Wait for the workflow to finish successfully.
6. Open the completed workflow run, scroll to **Artifacts**, and download `bloom-and-become-debug-apk`.
7. Extract the downloaded artifact ZIP. It contains `app-debug.apk`, which you can transfer to your Android phone and install.

This produces a debug APK for personal testing. It is not an iPad app; on iPad, use the PWA in Safari and choose Share → Add to Home Screen.

The workflow downloads Gradle and Android SDK components on GitHub's hosted runner. GitHub Actions has usage limits; public-repository standard runners are generally free, subject to GitHub's current terms and limits.
