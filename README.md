# Bigg Boss Hindi Time Announcer (Android App)

Announces the current time with minutes in Hindi in a deep Bigg Boss-style voice:
> "बिग बॉस चाहते हैं... अभी सुबह के 9 बजकर 16 मिनट हुए हैं।"

## Option 1: Build APK Automatically on GitHub (No Android Studio Needed)
1. Create a new repository on GitHub and upload the contents of `BiggBossHindiTimeApp` (making sure the `.github` folder is included).
2. Open the **Actions** tab in your GitHub repository — the **Build Android APK** workflow will run automatically (or click **Run workflow**).
3. Once it finishes, click the completed workflow run and download **BiggBossHindiTime-debug-apk** under **Artifacts**, then unzip it to get `app-debug.apk`.

## Option 2: Build Locally in Android Studio
1. Open this folder (`BiggBossHindiTimeApp`) in **Android Studio**.
2. Wait for Gradle sync to finish.
3. Click **Build > Build Bundle(s) / APK(s) > Build APK(s)** to generate `app-debug.apk`.
