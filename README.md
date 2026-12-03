# MySpace Notes Android project

A simple Android notes app. Notes are stored locally on the device in the app's WebView storage.

## Build an APK with GitHub Actions
1. Upload the contents of this project folder to the root of a GitHub repository on the `main` branch.
2. Open the repository's **Actions** tab.
3. Select **Build MySpace Notes APK** and choose **Run workflow** if it has not started automatically.
4. Open the completed run and download the **MySpace-Notes-APK** artifact.
5. Extract the downloaded ZIP. It contains `app-debug.apk`, which can be transferred to an Android phone and installed.

The debug APK is for testing. Notes are stored locally on the device and are not cloud-synced or backed up.
